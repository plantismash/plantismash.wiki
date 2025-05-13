# Welcome to the plantiSMASH Developer Wiki

This wiki is intended for advanced developers looking to customize plantiSMASH, modify detection rules, add new modules, and update the ClusterBlast database. This resource provides an overview of the core plantiSMASH infrastructure, detection rule implementation, and how to contribute to its development.

---

## **1. plantiSMASH 2.0+ Architecture**
### **1.1. General Layout**
plantiSMASH is built on **antiSMASH 3.0** as a subpackage, with additional modifications for plant-specific biosynthetic gene cluster (BGC) detection. The core structure includes:

- **`generic_modules`** → Modules that provide general predictions or searches, such as domain detection and clustering.
- **`output_modules`** → Modules responsible for generating HTML, GenBank, and other output formats.
- **`clusterrules.txt`** → The main rule set defining plantiSMASH’s detection logic.
- **`subgroup`** → A module for categorizing genes into functional subgroups using phylogenetic analysis.
- **`clusterblast`** → A module for finding homologous clusters in a database.

---

## **2. Customizing plantiSMASH Detection Rules**
### **2.1. How BGC Detection Works**
#### **2.1.1 Identifying Domains in Proteins**
plantiSMASH detects protein domains using **hmmerscan**. The following files control domain detection:

- `hmmdetails.txt` → Specifies which HMMs are used and their bitscore cutoffs.
- `filterhmmdetails.txt` → Ensures that only the highest bitscore domain matches are reported.
- `cluster_rules.txt` → Defines how identified domains are clustered into biosynthetic gene clusters (BGCs).

If `--full-hmmer` is used, **Pfam-A.hmm** is scanned, but results are only recorded in the output .gbk files.

#### **2.1.2 Clustering Neighboring Genes**
A rule in `cluster_rules.txt` is structured as:

```bash
Name		Rule				Cutoff (in kb)	Extension (in kb)
Product type	minimum(3,[required],[core_list])	5		   1
```

- **`core_list`** → Domains required for identifying the product type.
- **`required`** → HMMs that must be present for a cluster to be considered valid.
- **`Cutoff`** → Defines how far to search for neighboring genes.

The default clustering neighborhood is dynamically calculated:
```bash
left span = right span = Cutoff * (span of nearest 10 genes) / 10
```

Increasing `Cutoff` extends the clustering window.

#### **2.1.3 Filtering Clusters**
- Must contain at least **two different** domains (`--min-domain-number 2` by default).
- Must contain at least **three genes** with `required` HMMs and **similarity below 50%** (`--cdh-cutoff 0.5`).

#### **2.1.4 Output Formatting**
- Clusters are named based on their matching rule.
- Additional genes within the `Extension` region are included in output.

---

## **3. Implementing New Detection Rules**
### **3.1 Steps to Create a Rule**
1. **Check `hmmdetails.txt`** to verify that required HMMs are included. If missing, add them and update the file.
2. **Write a new rule** in `cluster_rules.txt`.
3. **Ensure formatting consistency** and avoid blank lines.
4. **Test the new rule** by running plantiSMASH with adjusted parameters (`--cdh-cutoff`, `--min-domain-number`).
5. **(Optional) Modify HTML Output** to apply new color schemes in `style.css` and `gene_colors.js`.

Examples of adding colour codes: 

Give violet background to `alkaloid` clusters on overview page
`antismash/output_modules/html/css/style.css`
```bash
.alkaloid {
  background-color: violet;
}
.alkaloid a {
  color: black;
}
````
Set cluster legend of genes with pyridoxal synthase domains HMMs matches.
`antismash/output_modules/html/js/gene_colors.js`
```bash
{ label: "pyridoxal synthase", color: "#4CAF50", members : ["plants/YjeF_N", "plants/Pyridox_oxidase", "plants/PNPOx_C"] },
````

---

## **4. The Subgroup Module**
### **4.1 What is the Subgroup Module?**
The **Subgroup Module** assigns genes to functional subgroups based on phylogenetic relationships. It currently supports:
- **Cellulose synthases (CSLs)** (Chung et al., 2020; Jozwiak et al., 2020)
- **UDP-glucuronosyltransferases (UGTs)** (Louveau & Osbourn, 2019)
- **Short-chain dehydrogenases/reductases (SDRs)** (Moummou et al., 2012)
- **Oxidosqualene cyclases (OSCs)** (Unpublished work)

### **4.2 Configuring the Module**
- Enable or disable subgroups in `Subgroup_Model.txt`.
- Update **reference trees** and **alignment files** in each family folder.
- Use `taxit` and `taxtastic` to create reference packages for new subgroups.

---

## **5. Updating the ClusterBlast Database**
### **5.1 What is ClusterBlast?**
ClusterBlast finds homologous BGCs in a database and reports matches.

**Configuration Files:**
- `plantgeneclusters.txt`
- `plantgeneclusterprots.fasta`
- `clusterblast_rules.txt` (defines filtering parameters)

### **5.2 How to Update the Database**
1. **Modify `clusterblast_rules.txt`** to adjust cluster minimum gene count.
2. **Download new genomes**, e.g., NCBI **Streptophyta reference genomes**:
   ```bash
   datasets download genome taxon 35493 --annotated --reference --include gbff --dehydrated --filename streptophyta_ref_anno.zip
   unzip streptophyta_ref_anno.zip -d ncbi_plant_ref_anno
   datasets rehydrate --directory ncbi_plant_ref_anno
   ```
3. **Run plantiSMASH with `--clusterblast`** to generate new clusters:
   ```bash
   nohup bash -c 'find ncbi_dataset/data -mindepth 1 -maxdepth 1 -type d -exec bash -c "python2 ../plantismash/run_antismash.py --update_clusterblast --limit -1 --taxon plants --outputfolder {}/for_blast_db {}/*.*" \; > clusterblast_database_making.log 2>&1' &
   ```
4. **Extract cluster statistics**:
   ```bash
   grep -E 'INFO: Numbers of clusters' clusterblast_database_making.log > clusters_numbers.txt
   ```

---

## **6. Contributing to plantiSMASH Development**
If you would like to contribute by adding new detection rules, improving modules, or updating the database, follow these steps:

1. **Clone the plantiSMASH GitHub repository:**
   ```bash
   git clone https://github.com/plantismash/plantismash.git
   ```
2. **Use a feature branch for modifications:**
   ```bash
   git checkout -b feature-new-detection-rule
   ```
3. **Submit a pull request with clear documentation.**

---

This wiki will continue to evolve as plantiSMASH development progresses. If you have questions, please submit an issue on GitHub or contact the development team.