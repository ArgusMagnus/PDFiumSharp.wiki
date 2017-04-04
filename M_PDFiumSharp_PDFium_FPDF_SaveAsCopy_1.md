# PDFium.FPDF_SaveAsCopy Method (FPDF_DOCUMENT, Stream, SaveFlags, Int32)
 

Saves a PDF document to a stream.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static bool FPDF_SaveAsCopy(
	FPDF_DOCUMENT document,
	Stream stream,
	SaveFlags flags,
	int version = 0
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />\[Missing <param name="document"/> documentation for "M:PDFiumSharp.PDFium.FPDF_SaveAsCopy(PDFiumSharp.Types.FPDF_DOCUMENT,System.IO.Stream,PDFiumSharp.SaveFlags,System.Int32)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:PDFiumSharp.PDFium.FPDF_SaveAsCopy(PDFiumSharp.Types.FPDF_DOCUMENT,System.IO.Stream,PDFiumSharp.SaveFlags,System.Int32)"\]</dd><dt>flags</dt><dd>Type: <a href="T_PDFiumSharp_SaveFlags">PDFiumSharp.SaveFlags</a><br />\[Missing <param name="flags"/> documentation for "M:PDFiumSharp.PDFium.FPDF_SaveAsCopy(PDFiumSharp.Types.FPDF_DOCUMENT,System.IO.Stream,PDFiumSharp.SaveFlags,System.Int32)"\]</dd><dt>version (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new PDF file version of the saved file. 14 for 1.4, 15 for 1.5, etc. Values smaller than 10 are ignored.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:PDFiumSharp.PDFium.FPDF_SaveAsCopy(PDFiumSharp.Types.FPDF_DOCUMENT,System.IO.Stream,PDFiumSharp.SaveFlags,System.Int32)"\]

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="Overload_PDFiumSharp_PDFium_FPDF_SaveAsCopy">FPDF_SaveAsCopy Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PDFium_FPDF_SaveAsCopy">PDFium.FPDF_SaveAsCopy(FPDF_DOCUMENT, FPDF_FILEWRITE, SaveFlags)</a><br /><a href="M_PDFiumSharp_PDFium_FPDF_SaveWithVersion">PDFium.FPDF_SaveWithVersion(FPDF_DOCUMENT, FPDF_FILEWRITE, SaveFlags, Int32)</a><br />