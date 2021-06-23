Below documentation requires that you have executed `composer install` in the root directory of this repository. See [composer installation instructions](https://getcomposer.org/doc/00-intro.md).

Note: I recommend you run this command only when you don't have any other changes in your current branch as running this command may change a lot of files (unless you run it only for a specific file).

On every commit Travis checks for coding styles. Many of these coding styles can be fixed by running below command:

```bash
vendor/bin/phpcbf 
```

You can also fix the coding styles for a specific file or directory only:

```bash
vendor/bin/phpcbf classes/ # for a directory
vendor/bin/phpcbf classes/WpMatomo.php # for a file
```

Here is an example output:

<img width="649" src="https://user-images.githubusercontent.com/273120/123026284-00b03a00-d430-11eb-8e20-bfe2e7a43546.png">

And using a diff you can inspect the made changes

<img width="613"  src="https://user-images.githubusercontent.com/273120/123026291-04dc5780-d430-11eb-8039-deda72dcce9d.png">

