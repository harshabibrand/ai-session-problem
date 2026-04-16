# ai-session-problem

## BG–POS Data Harmonisation Problem Statement

### Background  
BG and POS are expected to provide consistent and reconcilable views of commercial performance across key dimensions such as demographics, brands, price tier, geographies, and time. However, multiple discrepancies exist between the two systems that prevent accurate cross-system analysis and alignment.

These discrepancies can be grouped into **two distinct problem types** based on their nature and impact.

---

### Problem Type 1: Semantic Inconsistencies (Lower Complexity)

**Definition**  
Semantic inconsistencies occur when the same business concept exists in both BG and POS but is represented differently due to variations in naming, casing, formatting, or label conventions.

**Examples**  
- `LDA-24` vs `lda-24` in age definitions  
- `All` vs `all` for aggregate buckets  

**Impact**  
- Creates artificial BG-only or POS-only flags  
- Increases noise in alignment checks  
- Does not change underlying business meaning  

**Relevance**  
This is primarily a data standardisation issue.

---

### Problem Type 2: Structural and Logical Mismatches (Higher Complexity)

**Definition**  
Structural mismatches arise when BG and POS differ in how core dimensions are defined, scoped, or hierarchically related, resulting in genuine analytical incompatibility.

**Key Areas of Misalignment**  
- Brand versus price-tier assignment  
- Brand and country availability mismatches  
- Differences in brand, sub-brand, and global-brand hierarchies  
- Inconsistent treatment of “All”, “Other”, or residual categories  

**Impact**  
- Leads to irreconcilable metric differences  
- Undermines trust in dashboards and KPIs  
- Directly affects country-level, brand-level, and price tier analyses  

**Relevance**  
This is the primary harmonisation challenge and requires explicit business alignment and governance decisions.

---[BG_POS_Harmonisation Gaps - To Share.xlsx](https://github.com/user-attachments/files/26788189/BG_POS_Harmonisation.Gaps.-.To.Share.xlsx)


### Summary  
- Semantic issues are representational and low-risk.  
- Structural issues are logical, material, and non-trivial.  
- The second category is the core blocker to reliable BG–POS alignment.
