## Summary of the training process:

* **Progress**: Training advanced from step 200 to \~28,600, covering \~6.16 epochs.
* **Training loss**: Started at **9.17** and steadily dropped to around **1.38** by the end.
* **Evaluation loss**: Declined consistently, from \~**4.9** at epoch 0.04 down to \~**1.40** at epoch 6.16.
* **Gradient norm**: Decreased from \~1.37 at the start to \~0.2–0.3, indicating more stable updates.
* **Learning rate**: Gradually decayed from **0.0003** toward **0.000207**, following the scheduler.
* **Runtime**: \~69,736 seconds (\~19.4 hours) for this segment.

<img width="834" height="550" alt="image" src="https://github.com/user-attachments/assets/22f90bde-3b33-4899-ae25-19aa34081d6c" />

### Implications:

- Healthy convergence: The steady downward trend in both curves shows the model is learning effectively. No divergence or sudden spikes → the optimizer and learning rate schedule are working well.

- Controlled overfitting: The gap between training and evaluation loss is small and stable, suggesting the model isn’t overfitting yet.

- Gradient stability: Grad norms declined from ~1.3 to ~0.2–0.3, meaning updates are smoother and the network is settling into a good region of the loss surface.

- Performance outlook: With evaluation loss stabilizing around 1.4, further training may yield diminishing returns—useful to check downstream metrics like perplexity or task accuracy to decide when to stop.

