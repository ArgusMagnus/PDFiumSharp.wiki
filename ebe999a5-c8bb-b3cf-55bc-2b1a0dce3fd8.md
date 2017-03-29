# PDFium.FPDF_ImportPages Method (FPDF_DOCUMENT, FPDF_DOCUMENT, Int32, Int32[])
 

Imports pages from *src_doc* to *dest_doc*

**Namespace:**&nbsp;<a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static bool FPDF_ImportPages(
	FPDF_DOCUMENT dest_doc,
	FPDF_DOCUMENT src_doc,
	int index,
	params int[] srcPageIndices
)
```

**F#**<br />
``` F#
static member FPDF_ImportPages : 
        dest_doc : FPDF_DOCUMENT * 
        src_doc : FPDF_DOCUMENT * 
        index : int * 
        srcPageIndices : int[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>dest_doc</dt><dd>Type: <a href="29168dec-d1ed-ce8f-3e42-db607d95dc68">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />\[Missing <param name="dest_doc"/> documentation for "M:PDFiumSharp.PDFium.FPDF_ImportPages(PDFiumSharp.Types.FPDF_DOCUMENT,PDFiumSharp.Types.FPDF_DOCUMENT,System.Int32,System.Int32[])"\]</dd><dt>src_doc</dt><dd>Type: <a href="29168dec-d1ed-ce8f-3e42-db607d95dc68">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />\[Missing <param name="src_doc"/> documentation for "M:PDFiumSharp.PDFium.FPDF_ImportPages(PDFiumSharp.Types.FPDF_DOCUMENT,PDFiumSharp.Types.FPDF_DOCUMENT,System.Int32,System.Int32[])"\]</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero-based index of where the imported pages should be inserted in the destination document.</dd><dt>srcPageIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Zero-based indices of the pages to import in the source document</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:PDFiumSharp.PDFium.FPDF_ImportPages(PDFiumSharp.Types.FPDF_DOCUMENT,PDFiumSharp.Types.FPDF_DOCUMENT,System.Int32,System.Int32[])"\]

## See Also


#### Reference
<a href="8080e0e0-a41c-f2ed-43d3-50260daf4e7f">PDFium Class</a><br /><a href="e446b1b3-87f0-0434-c426-309af2f0d0e5">FPDF_ImportPages Overload</a><br /><a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp Namespace</a><br />