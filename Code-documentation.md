### Scripts ###

Follow the links below to view documentation on each of the scripts for running the weighted exclusivity test.

* [Process mutations (`process_mutations.py`)](https://github.com/raphael-group/weighted-exclusivity-test/wiki/Process-mutations)
* [Permute mutation data (`permute_matrix.py`)](https://github.com/raphael-group/weighted-exclusivity-test/wiki/Permute-mutation-data)
* [Compute mutation probabilities (`compute_mutation_probabilities.py`)](https://github.com/raphael-group/weighted-exclusivity-test/wiki/Compute-mutation-probabilities)
* [Compute exclusivity (`compute_exclusivity.py`)](https://github.com/raphael-group/weighted-exclusivity-test/wiki/Compute-exclusivity)

### API for exclusivity tests ###

We strive to make it easy to compute the weighted (WExT) or unweighted (CoMEt) test in your own Python scripts. We provide documentation of the interface for computing the weighted or unweighted test, as well as an example, below.

#### Weighted test (WExT) ####

The `weighted_test` computes the saddlepoint approximation or the exact _p_-value of WExT.

    weighted_test(t, x, p, method=EXACT, tail=ONE_GREATER, check=True, verbose=0)

| **Parameter** | **Required (Default)**  | **Description**                                           | 
| ------------- | ----------------------- | --------------------------------------------------------- |
| t             | True                    | Number of samples with an exclusive mutation.             |
| x             | True                    | List of length _k_ number of mutated samples per gene.    |
| p             | True                    | _k_ nested lists of length _N_ with the per gene, per patient mutation probabilities. |
| method        | False (`EXACT`)         | The method (`EXACT` or `SADDLEPOINT`) used to compute the _p_-value. |
| tail          | False (`ONE_GREATER`)   | The tail (currently only `ONE_GREATER` is implemented) used to compute the _p_-value. |
| check         | False (`True`)          | Flag whether to verify the given inputs.                 |
| verbose       | False (`0`)             | Flag verbose output.                                     |

#### Unweighted test (CoMEt) ####

The `unweighted_test` computes the saddlepoint approximation or the exact _p_-value of CoMEt.

    unweighted_test(t, x, tbl, method=EXACT, tail=ONE_GREATER, check=True, verbose=0)

| **Parameter** | **Required (Default)**  | **Description**                                                      | 
| ------------- | ----------------------- | -------------------------------------------------------------------- |
| t             | True                    | Number of samples with an exclusive mutation.                        |
| x             | True                    | List of length _k_ number of mutated samples per gene.               |
| tbl           | True                    | List representing a flattened contingency table.                     |
| method        | False (`EXACT`)         | The method (`EXACT` or `SADDLEPOINT`) used to compute the _p_-value. |
| tail          | False (`ONE_GREATER`)   | The tail (currently only `ONE_GREATER` is implemented) used to compute the _p_-value. |
| verbose       | False (`0`)             | Flag verbose output.                                                 |

#### Example ####

In this code example, we compute the weighted (WExT) and unweighted (CoMEt) tests directly.

    # Load required modules
    from weighted_exclusivity_test import weighted_test, unweighted_test, SADDLEPOINT, EXACT
    import numpy as np

    # Hard-code data and generate random mutation probabilities
    N   = 100
    k   = 3
    T   = 54
    X   = [ 29, 26, 19 ]
    tbl = [ 35, 22, 17, 5, 15, 0, 2, 2 ]
    P   = np.random.rand((k, N))
    
    # Compute the saddlepoint approximation of WExT
    weighted_test( T, X, P, method=EXACT )

    # Compute the exact and saddlepoint approximation of CoMEt 
    unweighted_test( T, X, tbl, method=SADDLEPOINT )
    unweighted_test( T, X, tbl, method=EXACT )


***
_Last modified: 2:56 PM Saturday, May 7, 2016 (EDT)_