# PRODUCT RELEASE CHECKLIST
* [ ] Unit testing (optional)
* [ ] Functional testing
* [ ] ```valgrind -v --leak-check=full --track-origins=yes ./releasable_product.exe```
* [ ] Latissimus_Dorsi wiki entry
* [ ] Top-level Makefile recipe named after the product
* [ ] Add new top-level Makefile recipe to the top-level recipe "all"
* [ ] Top-level README link to the wiki page
* [ ] Disable all DEBUG macros
    * [ ] Comment out ```#define HARKLE_DEBUG``` in ```Latissimus_Dorsi/3-Internals/Harklerror.h```
* [ ] Merge practice into master
* [ ] Tag a version (optional)