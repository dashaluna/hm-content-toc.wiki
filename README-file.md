**Resources**
- [Pippin Plugins - on readme.txt](https://pippinsplugins.com/how-to-properly-format-and-enhance-your-plugins-readme-txt-file-for-the-wordpress-org-repository/)
- [WP Plugin dev FAQ](https://wordpress.org/plugins/about/faq/)
- [WP example of readme file](https://wordpress.org/plugins/about/readme.txt)
- [WP Readme Validator](https://wordpress.org/plugins/about/validator/)

**.txt to .md**

To generate `.md` file from `.txt` file, I'm using [WP Readme to Github Markdown](https://github.com/benbalter/WP-Readme-to-Github-Markdown)

Run the command from the root plugin directory
`./vendor/bin/wp2md convert -i readme.txt -o README.md`

**Travis badge**

`[![Build Status](https://travis-ci.org/dashaluna/hm-content-toc.svg?branch=master)](https://travis-ci.org/dashaluna/hm-content-toc)`