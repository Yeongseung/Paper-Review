# Learning Physics From Video: Unsupervised Physical Parameter Estimation for Continuous Dynamical Systems 

## Initial Thoughts
This paper seems to be about system identification from video. As my understanding for now, By providing known equations, the model learns to focus on physically meaningful information from images and estimate constants in those equations, without explicit labeling.


I review the paper to learn how equations can be incorporated as prior knowledge and how they can provide a learning objective without explicitly labeled images.
## Reading Notes
> Moreover, we remove the need for frame prediction by implementing a KL-divergence-based loss function in the latent space, which avoids convergence to trivial solutions and reduces model size and compute.
>
> — Abstract

I think the authors might be referring to a conventional approach like this:

$$
(I_{t-1}, I_t)
\xrightarrow{\text{Encoder}}
(z_{t-1}, z_t)
\xrightarrow{\text{Known equation}}
\hat{z}_{t+1}
\xrightarrow{\text{Decoder}}
\hat{I}_{t+1}
$$
 
The loss would be something like: 

$$
\mathcal{L}=\text{MSE}(\hat{I}_{t+1}, I_{t+1})
$$

Their approach might look like 

$$
(I_{t-1}, I_t)
\xrightarrow{\text{Encoder}}
(z_{t-1}, z_t)
\xrightarrow{\text{Known equation}}
\hat{z}_{t+1}
$$

$$
I_{t+1}
\xrightarrow{\text{Encoder}}
z_{t+1}
$$

The Loss would be

$$
\mathcal{L}=\text{MSE}(\hat{z}_{t+1},z_{t+1})
$$

In the second architecture, the encoder could learn to output only zeros, for example. To prevent this, the authors use KL divergence. In contrast, the first architecture can naturally avoid such trivial solutions because it has to reconstruct different images.
## Takeaways

