* **Create a new nugget** : M-x freex-meta-find RET (or C-c f, but it will only work if you're already in freex-mode)

* **Find a nugget**:  M-x freex-meta-find RET (or C-c f, but it will only work if you're already in freex-mode)

* **Delete a nugget** : remove the corresponding file then run freex-meta-update-index. When prompted for a new filename for the deleted nugget just press Enter. The nugget will be removed from the database. You can use the python freex_sqlalchemy.py provided with the distribution to make sure it hase went away. In ipython, import freex_sqlalchemy then do freex_sqlalchemy.get_all_filenames() or freex_sqlalchemy.get_all_aliases()
