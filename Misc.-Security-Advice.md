### High Level Recommendations
* [Give me parameterized SQL, or give me death](https://blog.codinghorror.com/give-me-parameterized-sql-or-give-me-death/)
* [Fuzz testing](https://en.wikipedia.org/wiki/Fuzzing) is amazing.  If you haven't fuzz tested your file and network formats, it will probably find CVEs for you.  Hopefully only DoS vulnerabilities instead of RCE vulnerabilities if you're using Rust.  God help you if you're using C++.

### Misc.

> Bypassing most FILE Uploads filters by [@0xsapra](https://twitter.com/0xsapra)
> 
> * .htaccess <- upload htaccess
> * file.svg <- uploading svg = xss
> * file.SVg <- must try case mismatch
> * file.png.svg
> * file.php%00.png
> * file.png' or '1'='1
> * ../../file.png
> * file.'svg <- invalid ext. 
> [#bugbounty](https://twitter.com/hashtag/bugbounty?src=hashtag_click) [#bugbountytips](https://twitter.com/hashtag/bugbountytips?src=hashtag_click)
>
> <https://twitter.com/NandanLohitaksh/status/1573700686872997888>
