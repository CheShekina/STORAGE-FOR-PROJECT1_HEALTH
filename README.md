# STORAGE-FOR-PROJECT1_HEALTH
CREATE DATABASE proj1_health;
\c proj1_health

CREATE TABLESPACE ts_douala LOCATION '/var/lib/postgresql/ts_dla';
CREATE TABLESPACE ts_yaounde LOCATION '/var/lib/postgresql/ts_yde';

CREATE TABLE patient_visits (
    visit_id      BIGSERIAL,
    clinic_id     VARCHAR(10) NOT NULL,
    patient_name  TEXT NOT NULL,
    diagnosis     TEXT NOT NULL,
    recorded_by   TEXT DEFAULT current_user,
    PRIMARY KEY (visit_id, clinic_id)
) PARTITION BY LIST (clinic_id);

CREATE TABLE patient_visits_dla PARTITION OF patient_visits
    FOR VALUES IN ('DLA') TABLESPACE ts_douala;

CREATE TABLE patient_visits_yde PARTITION OF patient_visits
    FOR VALUES IN ('YDE') TABLESPACE ts_yaounde;

\db
\d+ patient_visits
