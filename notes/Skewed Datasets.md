![[Pasted image 20251021122806.png]]
Specifically, if it is a rare disease and if only 0.5 percent of the patients in your population have the disease, then if instead you wrote the program, that just said, print y equals 0. It predicts y equals 0 all the time. This very simple even non-learning algorithm, because it just says y equals 0 all the time, this will actually have 99.5 percent accuracy or 0.5 percent error. 

This really dumb algorithm outperforms your learning algorithm which had one percent error, much worse than 0.5 percent error. 
But I think a piece of software that just prints y equals 0, is not a very useful diagnostic tool. What this really means is that you can't tell if getting one percent error is actually a good result or a bad result. ==In particular, if you have== ==one algorithm that achieves 99.5 percent accuracy,== ==different one that achieves 99.2 percent accuracy,== ==different one that achieves 99.6 percent accuracy.==

It's difficult to know which of these is actually the best algorithm. Because if you have an algorithm that achieve 0.5 percent error and a different one that achieves one percent error and a different one that achieves 1.2 percent error, it's difficult to know which of these is the best algorithm. Because the one with the lowest error may be is not particularly useful prediction like this that always predicts y equals 0 and never ever diagnose any patient as having this disease.

quite possibly an algorithm that has one percent error, but that at least diagnosis some patients as having the disease could be more useful than just printing y equals 0 all the time. 

--- 

When working on problems with skewed data sets, we usually use a different error metric rather than just classification error to figure out how well your learning algorithm is doing. 

In particular, a common pair of error metrics are ==precision and recall==, which we'll define on the slide. In this example, y equals one will be the rare class, such as the rare disease that we may want to detect.
![[Pasted image 20251021123241.png]]
 ==In general, a learning algorithm with== ==either zero precision or== ==zero recall is not a useful algorithm.== But just as a side note, if an algorithm actually predicts zero all the time, precision actually becomes undefined because it's actually zero over. zero. But in practice, if an algorithm doesn't predict even a single positive, we just say that precision is also equal to zero.

### Trading off Precision and Recall

![[Pasted image 20251021124835.png]]
By raising this threshold, you predict y equals 1 only if you're pretty confident and what that means is that precision will increase because whenever you predict one, you're more likely to be right so raising the thresholds will result in higher precision, but it also results in lower recall because we're now predicting one less often and so of the total number of patients with the disease, we're going to correctly diagnose fewer of them. By raising this threshold to 0.7, you end up with higher precision, but lower recall.
![[Pasted image 20251021124907.png]]
On the flip side, suppose we want to avoid missing too many cases of the rare disease, so if what we want is when in doubt, predict y equals 1, this might be the case where if treatment is not too invasive or painful or expensive but leaving a disease untreated has much worse consequences for the patient. In that case, you might say, when in doubt in the interests of safety let's just predict that they have it and consider them for treatment because untreated cases could be quite bad.


## F1 Score 
For many applications, manually picking the threshold to trade-off precision and recall ==will be what you end up doing.== 

==It turns out that if you want to automatically== ==trade-off precision and recall== ==rather than have to do so yourself,== ==there is another metric called== the F1 score that is sometimes used to automatically combine precision recall to help you pick the best value or the best trade-off between the two.

in this example, Algorithm 2 has the highest precision, but Algorithm 3 has the highest recall, and Algorithm 1 trades off the two in-between, and so no one algorithm is obviously the best choice. In order to help you decide which algorithm to pick, it may be useful to find a way to combine precision and recall into a single score, so you can just look at which algorithm has the highest score and maybe go with that one.
![[Pasted image 20251021125433.png]]
If you were to compute the F1 score for these three algorithms, you'll find that the F1 score for Algorithm 1 is 0.444, and for the second algorithm is 0.175. You notice that 0.175 is much closer to the lower value than the higher value and for the third algorithm is 0.0392. F1 score gives away to trade-off precision and recall, and in this case, it will tell us that maybe the first algorithm is better than the second or the third algorithms