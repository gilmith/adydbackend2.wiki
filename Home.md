al falta de algo mejor...

MCP spring 

{
  "mcpServers": {
    "spring-docs": {
      "command": "npx",
      "args": ["@enokdev/springdocs-mcp@latest"]
    }
  }
}
from pathlib import Path
from fastmcp import FastMCP

mcp = FastMCP(name="mapstruct-formly-docs")

DOCS_ROOT = Path("./docs-store")
ALLOWED_LIBS = {"mapstruct", "formly"}


def _resolve_library_dir(library: str) -> Path:
    lib = library.lower().strip()
    if lib not in ALLOWED_LIBS:
        raise ValueError(f"Librería no soportada: {library}. Usa 'mapstruct' o 'formly'.")
    return DOCS_ROOT / lib


@mcp.tool
def search_docs(library: str, query: str, max_matches: int = 8) -> list[dict]:
    """Busca términos o anotaciones/propiedades en la documentación local de MapStruct o Formly."""
    base_dir = _resolve_library_dir(library)
    terms = [t.lower() for t in query.split() if t.strip()]
    results = []

    for file_path in base_dir.rglob("*"):
        if not file_path.is_file() or file_path.suffix.lower() not in {".md", ".adoc", ".txt"}:
            continue

        lines = file_path.read_text(encoding="utf-8", errors="ignore").splitlines()
        for idx, line in enumerate(lines, start=1):
            lower_line = line.lower()
            if all(term in lower_line for term in terms):
                start = max(1, idx - 4)
                end = min(len(lines), idx + 8)
                snippet = "\n".join(lines[start - 1 : end])
                results.append({
                    "file": str(file_path.relative_to(DOCS_ROOT)),
                    "line": idx,
                    "snippet": snippet,
                })
                if len(results) >= max_matches:
                    return results
    return results


@mcp.tool
def read_doc_section(file: str, start_line: int = 1, end_line: int = 120) -> str:
    """Lee un rango de líneas concreto de un documento de MapStruct o Formly."""
    target = (DOCS_ROOT / file).resolve()
    root_resolved = DOCS_ROOT.resolve()

    if not str(target).startswith(str(root_resolved)) or not target.is_file():
        raise ValueError("Ruta de documento no válida.")

    lines = target.read_text(encoding="utf-8", errors="ignore").splitlines()
    start_idx = max(0, start_line - 1)
    end_idx = min(len(lines), end_line)
    return "\n".join(f"{i + 1}: {lines[i]}" for i in range(start_idx, end_idx))


if __name__ == "__main__":
    mcp.run()