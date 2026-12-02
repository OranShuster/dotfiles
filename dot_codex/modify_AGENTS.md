{{- /* chezmoi:modify-template */ -}}
{{- /* Render managed instructions, keep the AICM-installed block from the live file. */ -}}
{{- includeTemplate "agent-instructions.md" . | trimSuffix "\n" -}}
{{- with regexFind `(?s)<!-- AICM:BEGIN -->.*<!-- AICM:END -->` .chezmoi.stdin }}{{ printf "\n\n%s" . }}{{ end -}}
