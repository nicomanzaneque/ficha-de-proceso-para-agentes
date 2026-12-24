# Ficha de proceso para agentes de IA

Dos páginas para escribir cómo se hace un trabajo en tu empresa antes de dárselo a un agente de IA. Qué lo inicia, qué dato manda, quién decide, cuándo se para y cómo sabes que ha salido bien.

La uso en NMC. Vale igual si luego montas el proceso con n8n, con Make, con Claude o si al final lo sigue haciendo una persona.

*English: a two-page Spanish template to document a business process before handing it to an AI agent, with a real example, test cases and a Claude skill.*

## Qué hay aquí

| Archivo | Para qué |
|---|---|
| [ficha.md](ficha.md) | La plantilla en blanco |
| [ejemplo-facturas.md](ejemplo-facturas.md) | La ficha rellena con un proceso nuestro, las facturas que recibimos de proveedores |
| [casos-de-prueba.csv](casos-de-prueba.csv) | Diez casos inventados de facturas para comprobar si tu agente se para cuando debe |
| [skill/ficha-de-proceso](skill/ficha-de-proceso/SKILL.md) | Una skill para que Claude te entreviste y rellene la ficha contigo |

## Cómo usarla

1. Siéntate con quien hace el trabajo y elegid cinco casos recientes, con alguno que saliera mal.
2. Reconstruid cada caso con los correos y los registros delante.
3. Cada vez que diga «depende», apuntad de qué depende y quién lo decide.
4. Rellenad la ficha. Lo que no sepáis se queda como `PENDIENTE`, con el nombre de quien lo tiene que resolver.
5. Probadla con otro caso y con alguien que no conozca el proceso. Si no sabe qué hacer, falta algo.

## Con Claude

Copia la carpeta de la skill y pídele «ayúdame a documentar un proceso».

```bash
git clone https://github.com/nicomanzaneque/ficha-de-proceso-para-agentes
mkdir -p ~/.claude/skills
cp -R ficha-de-proceso-para-agentes/skill/ficha-de-proceso ~/.claude/skills/
```

No le pegues contraseñas, datos de clientes ni facturas reales. Para rellenar la ficha no hacen falta.

## ¿Regla, agente o persona?

| Si el paso… | Suele encajar |
|---|---|
| se explica entero con condiciones claras | una regla fija |
| exige leer textos o documentos variados y el error se puede corregir | un agente, con revisión |
| tiene consecuencias que no se pueden deshacer | una persona, con la información ya preparada |

## Usarla y citarla

Licencia [CC BY 4.0](LICENSE). Puedes copiarla, cambiarla y usarla en tu empresa o con tus clientes, también si cobras. Solo tienes que citar de dónde sale:

> Manzaneque, N. (2026). *Ficha de proceso para agentes de IA*. NMC. https://github.com/nicomanzaneque/ficha-de-proceso-para-agentes

Si la usas y te falta un apartado, abre un issue y cuéntame el caso, sin datos de nadie.

## Autor

[Nico Manzaneque](https://nicomanzaneque.com), fundador de NMC, en Madrid. La explicación larga está en [cómo documentar un proceso antes de dárselo a un agente](https://nicomanzaneque.com/blog/documentar-procesos-para-agentes).
