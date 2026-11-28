# SKINMED: Diagrama entidad-relación

```mermaid
erDiagram
    usuarios ||--o{ historias_clinicas : elabora
    usuarios ||--o{ notas_evolucion : escribe
    usuarios ||--o{ consentimientos : recaba
    usuarios ||--o{ sesiones_foto : toma
    usuarios ||--o{ citas : atiende
    usuarios ||--o{ bitacora : genera

    pacientes ||--o| historias_clinicas : tiene
    pacientes ||--o{ notas_evolucion : tiene
    pacientes ||--o{ consentimientos : firma
    pacientes ||--o{ sesiones_foto : tiene
    pacientes ||--o{ citas : agenda
    pacientes ||--o{ bitacora : "registra cambios de"

    notas_evolucion ||--o{ procedimientos : incluye
    notas_evolucion |o--o{ notas_evolucion : corrige
    notas_evolucion |o--o{ sesiones_foto : documenta
    sesiones_foto ||--|{ fotografias : contiene
```

## Tablas y pantallas

| Tabla | Para qué sirve | Pantallas |
|---|---|---|
| usuarios | Médicos que entran al sistema; su nombre y cédula se imprimen en cada nota | Inicio de sesión, Registro, Perfil del médico |
| pacientes | Datos generales; folio y fecha se generan solos | Alta de paciente, Lista de pacientes, Ficha del paciente |
| historias_clinicas | Apartados de la NOM-004 (una por paciente) | Historia clínica |
| notas_evolucion | Cada consulta. Una corrección es una nota nueva con `corrige_nota_id` | Nueva consulta, Vista del expediente |
| procedimientos | Varios por nota: zona, producto, cantidad | Nueva consulta y procedimientos |
| consentimientos | Cartas firmadas; `tipo='fotografia'` autoriza fotos | Consentimiento informado |
| sesiones_foto / fotografias | Una sesión por fecha con hasta 3 ángulos | Captura de fotografías, Galería |
| citas | Citas y revaloraciones | Agenda |
| bitacora | Quién consultó, agregó o modificó qué | Bitácora de cambios |

## Reglas
- No se borran pacientes ni su expediente (`ON DELETE RESTRICT`). Para darlos de baja se usa `activo = false`.
- Las firmas y fotos se guardan como archivos; la base de datos solo guarda la ruta.
- La captura de fotos se bloquea si el paciente no tiene consentimiento con `tipo='fotografia'`.
- Próxima revaloración: consultar la cita programada futura más cercana del paciente.
