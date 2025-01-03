Sometimes, in-game descriptions aren't what they seem. Perhaps this can help you make better, more colorful descriptions.

1. [HTML Encoding](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Advanced-Descriptions#html-encoding)
2. [File Encoding](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Advanced-Descriptions#file-encoding)

## HTML Encoding
Making flavour text can be very cruel and unforgiving.

What if you wanted to use both quotation marks and a contraction like "don't"? You couldn't, because you need one of them to open and close the string!

We've browsed the game's core files and came to a simple conclusion; As long as you use HTML encoding for special characters, you're good to go.

Using HTML Encoding is easy as `&#49;&nbsp;&#50;&nbsp;&#51;` (1 2 3). This table shows some useful codes to use in description texts.

<table>
<tr>
<th> Code </th>
<th> Output character </th>
<th> Script input </th>
<th> Output in-game
</th></tr>
<tr>
<td> <pre>&amp;quot;&#xa;&amp;#34;&#xa;&amp;#x22;</pre> </td>
<td> A quotation mark </td>
<td> text="&amp;#x22;You couldn't do this before&amp;#x22;." </td>
<td> "You couldn't do this before."
</td></tr>
<tr>
<td> <pre>&amp;#39;&#xa;&amp;#x27;</pre> </td>
<td> An apostrophe </td>
<td> text='This would&amp;#x27;ve "CTD&amp;#x27;d".' </td>
<td> This would've "CTD'd".
</td></tr>
<tr>
<td> <pre>&amp;nbsp;&#xa;&amp;#160;&#xa;&amp;#xA0;</pre> </td>
<td> A non-breaking space </td>
<td> text="This is&amp;#xA0;&amp;#xA0;&amp;#xA0;some interesting&amp;#xA0;&amp;#xA0;formatting." </td>
<td> This is&#160;&#160;&#160;some interesting&#160;&#160;formatting.
</td></tr>
<tr>
<td> <pre>&amp;#10;&#xa;&amp;#xA;</pre> </td>
<td> A line break </td>
<td> text="Q: Question?&amp;#xA;A: Funny punchline." </td>
<td> Q: Question?<br/>A: Funny punchline.
</td>
</tr>
</table>

- As you can see, there's several ways to paste the same special character. You can use decimal or hexadecimal for the same character.
- Feel free to add more special characters to the table.

## File Encoding
To add special characters from another encoding, such as UTF-8, you can change your file encoding. It will run just as well, even though changing file encoding makes your mod files bigger.
This idea in practice can be found at the [Russian Translation](https://archive-community.dredmor.com/threads/translation-questions.6759/#post-84228) of Dungeons of Dredmor.