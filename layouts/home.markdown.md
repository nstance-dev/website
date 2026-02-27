{{- /* Static header */ -}}
# {{ .Site.Title }}: Next-Gen VM Auto-Scaler

> A faster alternative to traditional Auto-Scaling Groups (ASGs), replacing glue scripts and complexity with a cloud-agnostic VM provisioner for AWS, Google Cloud, and Proxmox with optional Kubernetes support.

- Website: {{ .Site.BaseURL }}
- GitHub: https://github.com/nstance-dev/nstance
- LLMs.txt: {{ .Site.BaseURL }}llms.txt

## Documentation
{{ with .Site.GetPage "/docs" }}
{{- range .RegularPages }}
- [{{ .Title }}]({{ .Permalink | strings.TrimRight "/" }}.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}
{{ range .Sections }}
### {{ .Title }}
{{ with .Description }}
> {{ . }}
{{ end }}
{{- range .Pages }}
- [{{ .Title }}]({{ .Permalink | strings.TrimRight "/" }}.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}
{{ end }}
{{- end }}
---

Tip: Append `.md` to any page URL to get the markdown version.
