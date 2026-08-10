# ncbi-sequence-alignment-of-Osmia-bicornis
A basic bioinformatics project that enables the alignment of FASTA sequences for the Osmia bicornis species obtained from the NCBI database.
[github 1..md](https://github.com/user-attachments/files/30916931/github.1.md)
# Osmia bicornis Genomic Alignment Pipeline (Work in Progress)

## Amaç
Bu proje, halka açık genomik dizileme verisini kalite kontrolünden geçirip
bir referans genoma hizalamayı amaçlayan bir bioinformatik iş akışı
(pipeline) uygulamasıdır. Şu an ilk aşamadadır (ön işleme + hizalama);
varyant çağırma ve gen düzeyi analizler ileride eklenecektir.

## Kullanılan Veriler (Kaynaklar)
Bu projede kullanılan tüm ham veriler halka açık veritabanlarından alınmıştır,
projeye özgü/özgün veri değildir:

- **Dizileme okumaları:** `ERR14897534` — [ENA/SRA](https://www.ebi.ac.uk/ena/browser/view/ERR14897534)
  üzerinden indirilen halka açık genomik DNA-seq verisi.
- **Referans genom:** `GCF_004153925.1` (Obicornis_v3) — NCBI RefSeq üzerinden
  indirilen *Osmia bicornis* (kırmızı duvar arısı) referans genom assembly'si.
  https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_004153925.1/

## Kullanılan Araçlar
- [fastp](https://github.com/OpenGene/fastp) v1.3.6 — kalite kontrolü ve adaptör kırpma
- [BWA](https://github.com/lh3/bwa) v0.7.19 — genomik DNA hizalama (bwa mem)
- [samtools](https://www.htslib.org/) — SAM/BAM işleme, sıralama, istatistik

Ortam: WSL2 (Ubuntu) üzerinde Miniconda3, bioconda/conda-forge kanalları
kullanılarak kuruldu.

## İş Akışı (Pipeline)

### 1. Kalite kontrolü ve adaptör kırpma
```bash
fastp -i ERR14897534.fastq.gz \
      -o ERR14897534_trimmed.fastq.gz \
      -h fastp_report.html \
      -j fastp_report.json
```

### 2. Referans genomu indeksleme
```bash
bwa index GCF_004153925.1_Obicornis_v3_genomic.fna
```

### 3. Hizalama (bwa mem)
```bash
bwa mem -t 4 \
    reference/GCF_004153925.1_Obicornis_v3_genomic.fna \
    reads/ERR14897534_trimmed.fastq.gz \
    > aligned.sam
```

### 4. SAM → sıralı BAM'a çevirme ve indeksleme
```bash
samtools sort -@ 4 -o aligned_sorted.bam aligned.sam
samtools index aligned_sorted.bam
```

### 5. Hizalama istatistikleri
```bash
samtools flagstat aligned_sorted.bam
```

## Sonuçlar

| Metrik | Değer |
|---|---|
| Toplam okuma | 18.724 |
| Birincil (primary) okuma | 18.570 |
| Hizalanan (mapped) okuma | 16.674 (%89.05) |
| Birincil hizalanan | 16.520 (%88.96) |
| Okuma tipi | Tek uçlu (single-end) |

%89'a yakın bir hizalama oranı, genomik DNA-seq verisi için iyi bir sonuç
olarak değerlendirilmektedir (genel kabul: >%80 başarılı sayılır).

## Sonraki Adımlar
- [ ] Varyant çağırma (variant calling)
- [ ] Belirli gen bölgelerinin incelenmesi
- [ ] Karşılaştırmalı analiz

## Not
Bu, öğrenme amaçlı ve devam eden bir pipeline uygulamasıdır. Kullanılan
ham veriler bana ait olmayıp yukarıda belirtilen halka açık kaynaklardan
alınmıştır.
