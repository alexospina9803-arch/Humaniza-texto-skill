# Humaniza Texto Skill

Una *skill* diseñada para asistentes de IA que transforma textos generados automáticamente en redacción natural, fluida y humana, eliminando patrones repetitivos y rastros típicos de inteligencia artificial.

## ¿Qué hace esta skill?

* **Elimina muletillas de IA:** Quita expresiones predecibles, conectores forzados y estructuras robóticas.
* **Mejora el ritmo y la naturalidad:** Varía la longitud de las oraciones para lograr una lectura orgánica.
* **Conserva la intención original:** Mantiene el mensaje, los datos clave y el tono que necesitas sin alterar el significado.

## Instalación rápida

Si usas herramientas compatibles con el estándar abierto de *Agent Skills* (como Claude Code, Cursor, GitHub Copilot o Gemini CLI), instálala ejecutando este comando en tu terminal:

```bash
npx skills add alexospina9803-arch/Humaniza-texto-skill
```

### Instalación manual

1. Descarga el archivo `SKILL.md` de este repositorio.
2. Guárdalo dentro de la carpeta de *skills* de tu proyecto o entorno global:
   * **Claude Code:** `.claude/skills/humaniza-texto/SKILL.md`
   * **GitHub Copilot:** `.github/skills/humaniza-texto/SKILL.md`
   * **Claude Desktop / Web:** Comprime el archivo `SKILL.md` en formato `.zip`, cámbiale la extensión a `.skill` y súbelo en **Ajustes > Capacidades**.

## Cómo usarla

Una vez instalada, pídele a tu asistente que aplique la *skill* sobre cualquier borrador:

> *"Usa la skill humaniza-texto para reescribir este párrafo y que suene más natural."*

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENCIA](LICENCIA) para más detalles.
