Quotation from Golang.org: (https://blog.golang.org/strings)

Source code in Go is _defined_ to be UTF-8 text; no other representation is allowed. That implies that when, in the source code, we write the text `⌘` the text editor used to create the program places the UTF-8 encoding of the symbol ⌘ into the source text. When we print out the hexadecimal bytes, we're just dumping the data the editor placed in the file.
