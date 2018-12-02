Welcome to the hesim wiki!

For now, this is just a task list.

- [ ] Add exceptions in check.params_surv for 'aux' element.
- [X] Throw error if math::quad() does not convergence.
- [X] Occasionally a sampled time_stop = 0 with IndivCtstm method $sim_disease(). Why? It was a precision issue with small doubles. See [this](https://github.com/InnovationValueInitiative/hesim/commit/984d616c64220c085f01a040565d9b69ffd33a52#diff-808b16a1ecbb35add349cb00aeb0a5c9R62) commit.
- [ ] Add errors to get_input_data_id_vars in input_data.R
- [X] Fix indexing for IndivCtstmTrans$hazard() and IndivCtstmTrans$cumhazard().
- [X] Correct nmb_summary() in cea.R
- [X] Do we need "indiv_ctstm_disprog" class? Even if so, make it a data table with attributes and not a list.
