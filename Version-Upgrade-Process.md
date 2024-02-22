Following guide details out the steps followed in the upgrade process for IR2Vec.

1. IR2Vec binary compile
2. Boost .c++ files compilation with the relevant LLVM version.
3. CPU/SPEC .c++ files compilation with the relevant LLVM version.
   1. For more information regarding this step, refer [here](collect_ir/spec/README.md).
4. Collect the paths to all these compiled .ll / .o files in a single place using the scripts [spec](collect_ir/spec/get_ll_files_list.py) and [boost](collect_ir/boost/get_ll_files_list.py).
5. Once this is done, we go to the seed_embedding folder in the main IR2Vec repository.
6. Run the triplets.sh folder with the updated llvm version. Instructions to run the same are available [here](../IR2Vec/seed_embeddings/README.md).
7. In this same file, we also have the instructions to the next step, i.e., generate the embeddings files. The relevant files are going to be [preprocess.py](../IR2Vec/seed_embeddings/OpenKE/preprocess.py) and [generate_embedding.py](../IR2Vec/seed_embeddings/OpenKE/generate_embedding.py)
8. Once we have generated the embeddings files, we have to use the embeddings file and how many analogies are passing with it.
   1. This shall be done as follows.
   2. Go to [analogies.py](correctionNess/analogy/analogy.py) . Add the path to the embeddings file in this code. Run the code.
   3. The aim of this exercise is to generate an embedding file that has better performance than the state-of-the-art so far.
   4. For that, we play around with the hyperparameters in `generate_embedding.py` and create multiple embeddings files ( prefereably using `tmux` etc. and run them with `analogy.py` as mentioned in these previous steps )
   5. Record your results.
9. Once we are able to identify the relevant embedding files ( based on performance in `analogy.py` or some other parameter as decided, the next step is to update the `oracle` and get the `test_suite` working.)
   1. Here, two files are of importance. `generate_llfiles.sh` and `generateOracle.sh`. Run both of these files with the appropriate version of `llvm`.
   2. Modify `CMakeLists.txt` in the `test-suite` folder with the appropriate changes.
   3. Similarly modify `sanity_check.sh.cmake` file with the appropriate paths for vocabulary, llvm version etc.
10. Go to the `build` folder. and run `make verify-all`. This will run two commands `make verify-symbolic` and `make verify-floaware`. These should run perfectly.
11. Update `test.yml` in github workflows.
12. Install `pre-commit` in a fresh conda environment. To test locally, run `pre-commit` install, followed by `pre-commit run --all-files`.
