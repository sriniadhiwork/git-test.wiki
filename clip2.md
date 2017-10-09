delete from caliphr.hqmf_data_criteria;
delete from caliphr.hqmf_attribute;

delete from caliphr.result_patient;
delete from caliphr.result_supplemental;
delete from caliphr.result;
delete from caliphr.hqmf_population_set;
delete from caliphr.hqmf_population;
delete from caliphr.hqmf_document; /*  foreign key constraint "fk_hqmf_doc_id" on table "hqmf_attribute" */ /* foreign key constraint "fk_hqmf_doc_id" on table "hqmf_data_criteria"*/
delete from caliphr.organization_calculation_set;
delete from caliphr.calculation_set_parameter;
delete from caliphr.calculation_set; /* ERROR: update or delete on table "calculation_set" violates foreign key constraint "fk_calculation_id" on table "hqmf_document"*/


delete from caliphr.patient_procedure;
delete from caliphr.patient_result;
delete from caliphr.patient_medication;
delete from caliphr.patient_payer;
delete from caliphr.patient_phone_number_secure;
delete from caliphr.patient_phone_number;
delete from caliphr.patient_encounter;
delete from caliphr.clinical_document_parse_error;
delete from caliphr.clinical_document; /* fk_document_id" on table "clinical_document_parse_error"*/
delete from caliphr.patient_info_secure;
delete from caliphr.patient_problem;
delete from caliphr.patient_social_history;
delete from caliphr.application_user_audit_patient;
delete from caliphr.patient_allergy;
delete from caliphr.patient_medical_equipment;
delete from caliphr.patient_info; /* "fk_patient_id" on table "clinical_document"*/ /*  "fk_patient_id" on table "patient_encounter" */
/* "patient_info" violates foreign key constraint "fk_patient_id" on table "patient_phone_number" *//* "fk_patient_id" on table "patient_payer" */
/* "fk_patient_id" on table "patient_medication" */ /*"fk_patient_id" on table "result_patient"*/ /* "fk_patient_id" on table "patient_problem" */
/* "fk_patient_id" on table "patient_result" */ /*"fk_patient_id" on table "patient_procedure" */

delete from caliphr.practice_location_provider;
delete from caliphr.provider;