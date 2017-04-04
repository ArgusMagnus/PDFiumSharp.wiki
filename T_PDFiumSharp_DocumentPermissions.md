# DocumentPermissions Enumeration
 

Flags specifying document permissions.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum DocumentPermissions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.Print">**Print**</td><td>4</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 2: Print the document. For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Print the document (possibly not at the highest quality level, depending on whether PrintHighQuality is also set).</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.Modify">**Modify**</td><td>8</td><td>Modify the contents of the document by operations other than those controlled by ModfiyAnnotations, FillInForms and AssembleDocument.</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.ExtractTextAndGraphics">**ExtractTextAndGraphics**</td><td>16</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 2: Copy or otherwise extract text and graphics from the document, including extracting text and graphics (in support of accessibility to users with disabilities or for other purposes). For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Copy or otherwise extract text and graphics from the document by operations other than that controlled by ExtractTextAndGraphics2.</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.ModfiyAnnotations">**ModfiyAnnotations**</td><td>32</td><td>Add or modify text annotations, fill in interactive form fields, and, if Modify is also set, create or modify interactive form fields (including signature fields).</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.FillInForms">**FillInForms**</td><td>256</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Fill in existing interactive form fields (including signature fields), even if ModfiyAnnotations is not set.</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.ExtractTextAndGraphics2">**ExtractTextAndGraphics2**</td><td>512</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Extract text and graphics (in support of accessibility to users with disabilities or for other purposes).</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.AssembleDocument">**AssembleDocument**</td><td>1024</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Assemble the document (insert, rotate, or delete pages and create bookmarks or thumbnail images), even if Modify is not set.</td></tr><tr><td /><td target="F:PDFiumSharp.DocumentPermissions.PrintHighQuality">**PrintHighQuality**</td><td>2048</td><td>For <a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a> of 3 or greater: Print the document to a representation from which a faithful digital copy of the PDF content could be generated. When PrintHighQuality is not set (and Print is set), printing is limited to a low-level representation of the appearance, possibly of degraded quality.</td></tr></table>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">PdfDocument.SecurityHandlerRevision</a><br /><a href="M_PDFiumSharp_PDFium_FPDF_GetSecurityHandlerRevision">PDFium.FPDF_GetSecurityHandlerRevision(FPDF_DOCUMENT)</a><br />

#### Other Resources
<a href="http://wwwimages.adobe.com/content/dam/Adobe/en/devnet/pdf/pdfs/PDF32000_2008.pdf" target="_blank">PDF Reference: Table 22</a><br />