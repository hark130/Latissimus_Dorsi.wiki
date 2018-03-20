# PRODUCT RELEASE CHECKLIST
* [ ] Unit testing (optional)
* [ ] Functional testing
* [ ] ```valgrind -v --leak-check=full --track-origins=yes ./releasable_product.exe```
* [ ] Top-level Makefile recipe named after the product
* [ ] Add new top-level Makefile recipe to the top-level recipe "all"
* [ ] Add a dedicate Latissimus_Dorsi wiki entry
* [ ] Add a synopsis to the [Releasable Products](Releasable-Products) wiki page
* [ ] Add an entry to the top-level [README](https://github.com/hark130/Latissimus_Dorsi/blob/practice/README.md)
* [ ] Disable all DEBUG macros
    * [ ] Comment out ```#define HARKLE_DEBUG``` in [Latissimus_Dorsi/3-Internals/Harklerror.h](https://github.com/hark130/Latissimus_Dorsi/blob/practice/3-Internals/Harklerror.h)
* [ ] Merge practice into master
* [ ] Tag a version (optional)