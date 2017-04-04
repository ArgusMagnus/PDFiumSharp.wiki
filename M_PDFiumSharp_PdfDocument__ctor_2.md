# PdfDocument Constructor (Stream, Int32, String)
 

Loads a <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a> from '*count*' bytes read from a *stream*. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public PdfDocument(
	Stream stream,
	int count = 0,
	string password = null
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:PDFiumSharp.PdfDocument.#ctor(System.IO.Stream,System.Int32,System.String)"\]</dd><dt>count (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to read from the *stream*. If the value is equal to or smaller than 0, the stream is read to the end.</dd><dt>password (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="password"/> documentation for "M:PDFiumSharp.PdfDocument.#ctor(System.IO.Stream,System.Int32,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PdfDocument">PdfDocument Class</a><br /><a href="Overload_PDFiumSharp_PdfDocument__ctor">PdfDocument Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />