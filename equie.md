# supply-chain-logistics-
supply chain logistics dashboard 

supply chain
 Create and use a new conda environment:

    # Create (with a specific Python version)
    conda create -n myenv python=3.11

    # Activate
    conda activate myenv

    # Install packages
    conda install numpy pandas
    # or with pip inside the env
    pip install -r requirments.txt

    # Deactivate when done
    conda deactivate

    Useful extras:

    conda env list                      # list all envs
    conda env remove -n myenv           # delete an env
    conda env export > environment.yml  # save the env
    conda env create -f environment.yml # recreate from file

    Your repo has a requirments.txt (note the spelling), so after activating the env you can run pip install -r requirments.txt.