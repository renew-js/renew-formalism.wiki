Formalism plugins should not provide any importing or exporting logic apart from serializers and parsers.

**Serializers** take objects of elements (e.g. from `exporter.getExport()`) and turn them into strings that can then be saved as files for example.

**Parsers** take these strings and convert them back into objects of elements that can be imported (e.g. with `importer.import(data)`).