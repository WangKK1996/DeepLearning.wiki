# 一些小tips
## 1、计算正确率：
Plot the decision boundary for logistic regression

> plot_decision_boundary(lambda x: clf.predict(x), X, Y)

> plt.title("Logistic Regression")

Print accuracy

> LR_predictions = clf.predict(X.T)

> print ('Accuracy of logistic regression: %d ' % float((np.dot(Y,LR_predictions) + np.dot(1-Y,1-LR_predictions))/float(Y.size)*100) +'% ' + "(percentage of correctly labelled datapoints)")

重点在于这个**np.dot(Y,LR_predictions) + np.dot(1-Y,1-LR_predictions)**,学习了学习了。

 ## 2、算one-hot encoding
 比较骚的是直接用new_x = (x > threshold)