<script type="text/javascript" id="MathJax-script" async
  src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.0.0/es5/latest?tex-mml-chtml.js">
</script>

This page contains descriptions of the different models implemented in this package. The models are broadly divided into two categories: Goal Models and Result Models. Goal Models are those which attempt to predict the score of a game, while Result Models only attempt to predict the result (win, draw, loss). Generally, Goal Models are based on [Poisson regression](https://en.wikipedia.org/wiki/Poisson_regression) and Result Models are based on [ordinal regression](https://en.wikipedia.org/wiki/Ordered_logit), though the details vary from model to model.

# Result Models

## Symmetric Ordinal Regression (Basic Model)

This is the first model that I wrote and by far the simplest. It involves 22 parameters: 20 representing the strength of each of the 20 teams ($s_i$ for $i=1,\dots,20$)

# Goal Models

## Numberphile Model

Description TBD. In the mean time watch [this video from Numberphile](https://www.youtube.com/watch?v=Vv9wpQIGZDw) that inspired the model, and the [follow up video](https://www.youtube.com/watch?v=Zs2M7gWSbTg) with details about the model.

## Simplified Model

## Hierarchical Model