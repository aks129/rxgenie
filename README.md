# 🧞‍♂️ RxGenie: Pharmacy AI

**RxGenie** is an intelligent, standards-native AI copilot and clinical decision support system designed for modern pharmacy workflows, medication safety, prior authorization intelligence, and patient-centered pharmacotherapy.

---

## 🚀 Core Features & Architecture

- **Clinical Decision Support & Safety Engine**: Multi-factor interaction checking (DDI, Drug-Allergy, Drug-Lab, Drug-Condition, and Pharmacogenomics) grounded in FDA DailyMed Structured Product Labels (SPL) and NLM RxNorm.
- **Structured SIG & Dosage Parser**: Converts natural language prescription directions into validated, computable HL7® FHIR® `Dosage` structures.
- **Intelligent Prior Authorization (ePA)**: Leverages FHIR Da Vinci (CRD, DTR, PAS) to expedite payer approvals, identify documentation requirements, and suggest therapeutic alternatives.
- **Multimodal Prescription Label Intelligence**: OCR and vision-based parsing for prescription bottles, blister packs, and medication orders.
- **Patient Counseling & Adherence Companion**: Tailored, plain-language medication explanations, food/alcohol interaction advisories, and missed dose guidance.

---

## 🏥 Healthcare Standards & Interoperability

- **HL7® FHIR® R4 / R5**: Native resources (`MedicationRequest`, `MedicationDispense`, `MedicationKnowledge`, `AllergyIntolerance`, `Observation`).
- **CDS Hooks**: Real-time integration into provider ordering and pharmacy dispensing workflows (`medication-prescribe`, `order-select`).
- **SMART® on FHIR**: Embeddable within leading EHRs and Pharmacy Management Systems.
- **Terminology**: RxNorm, NDC, SNOMED CT, LOINC, CVX.

---

## 🛠️ Project Structure (Upcoming)

```text
rxgenie/
├── apps/
│   ├── web/               # Next.js / SMART on FHIR pharmacist & patient web portal
│   └── docs/              # Documentation & specs
├── services/
│   ├── api/               # FastAPI backend & FHIR / CDS Hooks endpoints
│   ├── agent/             # LangGraph / PydanticAI clinical reasoning agents
│   └── knowledge/         # DailyMed SPL, RxNorm, and vector store indexing
└── packages/
    └── fhir-types/        # Shared clinical types and schemas
```

---

## 📄 License
Apache 2.0 or MIT (TBD)
