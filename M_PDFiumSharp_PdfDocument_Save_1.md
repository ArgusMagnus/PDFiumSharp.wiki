# PdfDocument.Save Method (String, SaveFlags, Int32)
 

Saves the <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a> to the file system.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public bool Save(
	string filename,
	SaveFlags flags = SaveFlags.None,
	int version = 0
)
```


#### Parameters
&nbsp;<dl><dt>filename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="filename"/> documentation for "M:PDFiumSharp.PdfDocument.Save(System.String,PDFiumSharp.SaveFlags,System.Int32)"\]</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_SaveFlags">PDFiumSharp.SaveFlags</a><br />\[Missing <param name="flags"/> documentation for "M:PDFiumSharp.PdfDocument.Save(System.String,PDFiumSharp.SaveFlags,System.Int32)"\]</dd><dt>version (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new PDF file version of the saved file. 14 for 1.4, 15 for 1.5, etc. Values smaller than 10 are ignored.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:PDFiumSharp.PdfDocument.Save(System.String,PDFiumSharp.SaveFlags,System.Int32)"\]

## See Also


#### Reference
<a href="T_PDFiumSharp_PdfDocument">PdfDocument Class</a><br /><a href="Overload_PDFiumSharp_PdfDocument_Save">Save Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />