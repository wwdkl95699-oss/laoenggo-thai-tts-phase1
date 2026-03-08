# Thai TTS Dataset — Phase 1 (Phonetic Coverage)

This dataset is part of the LaoEngGo speech project and focuses on full Thai phonetic coverage with controlled delivery and consistent pacing.  
It is designed for acoustic modeling, alignment workflows, CPS analysis, structured curriculum training, and general Thai TTS experimentation.

## Dataset Download

Full dataset:

https://laoenggo.com/docs/thai_foundation_phase1.tar.gz

SHA256: <e262a37ad5b4a58669d2c495fd6418b11cd2a0b3b4524ae2464a7cd807d15fc7>

(sample.wav included in repo for preview)

---

## Dataset Overview

• Speaker: Phim  
• Language: Thai  
• Phase: 1 (phonetic coverage baseline)  
• Recording style: calm, neutral, controlled  
• Segmentation: sentence-level (one sentence per file)  
• Total files: XXX  
• Total duration: 89.5 minutes  

This phase prioritizes phonetic balance, stability, and clean articulation over expressive variation.

---

## Hardware & Recording Environment

### Hardware
• Interface: Focusrite Solo (3rd Gen)  
• Microphone: RØDE NT1  
• Monitoring chain: consistent gain staging, calibrated levels

### Environment
Recorded in a treated room using wood wool dampening.  
(Not a full studio — but near-studio quality conditions.)

### Quality Notes

Recorded under controlled near-studio conditions with:

• low noise floor  
• consistent mic distance  
• stable gain staging  
• minimal room coloration  
• clean waveform consistency  

Designed for reliable acoustic modeling and alignment stability.

---

## Methodology (How We Achieved 100% Coverage)

Phonetic completeness was verified using:

Thai TTS Phonetic Coverage Analyser v3.8

This script performs full structural analysis at the syllable level using PyThaiNLP tokenization and rule-based phonological parsing.

Coverage was achieved through an iterative workflow:

1. Draft corpus  
2. Run analyser  
3. Identify gaps  
4. Patch corpus  
5. Repeat until full coverage reached

---

## What the Coverage Script Measures

### 1. Full Tone Matrix Coverage

Tracks every valid combination of:

• consonant class (mid / high / low)  
• tone mark (0–4)  
• syllable type:

• live_open_long  
• live_sonorant_final  
• dead_stop_final  
• dead_open_short  

Coverage = PASS only when all standard tone-rule cells are present.

---

### 2. Complete Consonant Coverage (44 Letters)

Measures:

• anywhere in text  
• syllable-initial usage  
• phonemic-final usage  

All 44 Thai consonants confirmed present.

---

### 3. Cluster Coverage

Tracks both:

Modern clusters  
กร กล กว ขร ขล ขว คร คล คว ตร ปร ปล พร พล ทร

Sanskrit/Pali clusters  
กษ สร สต สน สม สว จร อร

Also includes silent ห clusters:

หง หน หม หย หร หล หว หฬ

---

### 4. Full Vowel Form Coverage

Tracks all canonical Thai vowel forms including:

• short / long pairs  
• diphthongs  
• complex vowels  
• rare forms (ฤ ฤๅ ฦ ฦๅ)

---

### 5. Final Consonant Distribution

Ensures phonemic finals appear across:

ก ด บ ง น ม ย ว

---

### 6. Dead vs Live Syllable Balance

Tracks full subtype distribution:

• dead_stop_final  
• dead_open_short  
• live_sonorant_final  
• live_open_long  

---

### 7. Orthographic Edge Coverage

Includes tracking of:

• ฯ / ฯลฯ  
• ๆ  
• Thai numerals  
• sara am (ำ)  
• mai taikhu (็)  
• ro han (รร)  
• karan (์)

---

### 8. Prosody Proxies

Corpus includes natural conversational rhythm via:

Question particles  
ไหม เหรอ หรือ มั้ย หรอ  

Final particles  
นะ ครับ ค่ะ เลย สิ นะคะ  

Emotional markers  
โอ้ อ้าว เฮ้ย โธ่ อุ๊ย ว้าย  

---

### 9. Implicit Vowel Detection

Script detects implicit vowels via consonant clustering rules  
(e.g., ขนม สนม กนก)

---

### 10. Parser Confidence Tracking

Confidence measured via syllable parsing success rate.

---

## Phase Verdict Criteria (Pass Conditions)

Phase 1 marked COMPLETE only when:

✓ tone matrix fully covered  
✓ all 44 consonants present  
✓ clusters covered  
✓ vowel forms covered  
✓ final consonants covered  
✓ dead syllable subtypes covered  
✓ implicit vowels present  
✓ prosody present  

Final result:

✓ PHASE COMPLETE  
✓ NO CRITICAL GAPS FOUND

---

## Intended Use

Recommended for:

• VITS  
• StyleTTS2  
• alignment training  
• curriculum-based fine-tuning  
• CPS benchmarking  
• linguistic analysis pipelines  

Not designed for:

• expressive modeling  
• conversational tone training  
• emotional synthesis

(covered in later phases)

---

## Notes

This dataset is intentionally minimal, controlled, and structured.  
Expressive variation will be introduced in later phases.

---

## License

Internal research dataset — LaoEngGo project.
