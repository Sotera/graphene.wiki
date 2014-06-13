To get around Eclipse validation errors on HTML entity codes you have to declare 
them as part of the doc type, by putting this at the top of the page.

e.g for "\&nbsp;" use this:
```code
<!DOCTYPE html [<!ENTITY nbsp "&#160;">]>
```

To include several entity declarations, do this instead:
```code
<!DOCTYPE html [<!ENTITY nbsp "&#160;"> <!ENTITY copy "&#169;">  <!ENTITY bull "&#8226;"> ]>
```

There are other examples out there, like copyright symbols, currencies, etc.
<table>
	<tr>
		<th colspan="4">
			HTML Symbol Examples
		</th>
	</tr>
	<tr>
		<td> &#160 </td>
		<td> &nbsp </td>
		<td> non-breaking space </td>
		<td> ISO8559-1 </td>
	</tr>
	<tr>
		<td> &#169 </td>
		<td> &copy </td>
		<td> copyright sign </td>
		<td> ISO8559-1 </td>
	</tr>
	<tr>
		<td> &#174 </td>
		<td> &reg </td>
		<td> registered trademark sign </td>
		<td> ISO8559-1 </td>
	</tr>
	<tr>
		<td> &#178 </td>
		<td> &sup2 </td>
		<td> superscript 2 (squared) </td>
		<td> ISO8559-1 </td>
	</tr>
	<tr>
		<td> &#179 </td>
		<td> &sup3 </td>
		<td> superscript 3 (cubed) </td>
		<td> ISO8559-1 </td>
	</tr>
	<tr>
		<td> &#34 </td>
		<td> &quot </td>
		<td> quotation mark </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#38 </td>
		<td> &amp </td>
		<td> ampersand sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#60 </td>
		<td> &lt </td>
		<td> less than sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#62 </td>
		<td> &gt </td>
		<td> greater than sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8211 </td>
		<td> &ndash </td>
		<td> en dash </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8212 </td>
		<td> &mdash </td>
		<td> em dash </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8216 </td>
		<td> &lsquo </td>
		<td> left single quote </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8217 </td>
		<td> &rsquo </td>
		<td> right single quote </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8220 </td>
		<td> &ldquo </td>
		<td> left double quotation mark </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8221 </td>
		<td> &rdquo </td>
		<td> right double quotation mark </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8226 </td>
		<td> &bull </td>
		<td> small black circle, bullet </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8224 </td>
		<td> &dagger </td>
		<td> dagger sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8225 </td>
		<td> &Dagger </td>
		<td> double dagger sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8242 </td>
		<td> &prime </td>
		<td> prime = minutes = feet </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8243 </td>
		<td> &Prime </td>
		<td> double prime = seconds = inches </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8249 </td>
		<td> &lsaquo </td>
		<td> single left pointing angle quote </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8250 </td>
		<td> &rsaquo </td>
		<td> single right pointing angle quote </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8364 </td>
		<td> &euro </td>
		<td> euro currency sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8482 </td>
		<td> &trade </td>
		<td> registered trademark sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#732 </td>
		<td> &tilde </td>
		<td> tilde sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#710 </td>
		<td> &circ </td>
		<td> circumflex (or caret) sign </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#9824 </td>
		<td> &spades </td>
		<td> black spade suit </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#9827 </td>
		<td> &clubs </td>
		<td> black clubs suit </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#9829 </td>
		<td> &hearts </td>
		<td> black heart suit </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#9830 </td>
		<td> &diams </td>
		<td> black diamonds suit </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#9674 </td>
		<td> &loz </td>
		<td> lozenge </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8592 </td>
		<td> &larr </td>
		<td> left arrow </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8594 </td>
		<td> &rarr </td>
		<td> right arrow </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8593 </td>
		<td> &uarr </td>
		<td> up arrow </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8595 </td>
		<td> &darr </td>
		<td> down arrow </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#8596 </td>
		<td> &harr </td>
		<td> right-left arrow </td>
		<td> ISO10646 </td>
	</tr>
	<tr>
		<td> &#172 </td>
		<td> &not </td>
		<td> NOT sign </td>
		<td>  </td>
	</tr>
</table>