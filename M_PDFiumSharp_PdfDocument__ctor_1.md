# PdfDocument Constructor (Byte[], Int32, Int32, String)
 

Loads a <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a> from memory. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public PdfDocument(
	byte[] data,
	int index = 0,
	int count = -1,
	string password = null
)
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Byte array containing the bytes of the PDF document to load.</dd><dt>index (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first byte to be copied from *data*.</dd><dt>count (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to copy from *data* or a negative value to copy all bytes.</dd><dt>password (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="password"/> documentation for "M:PDFiumSharp.PdfDocument.#ctor(System.Byte[],System.Int32,System.Int32,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PdfDocument">PdfDocument Class</a><br /><a href="Overload_PDFiumSharp_PdfDocument__ctor">PdfDocument Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />