# Prerequisites

Make sure to have python 2.7 and higher.

`sudo -H easy-install pip` install pip

`sudo -H pip install --upgrade pip` upgrade pip

`sudo -H pip install --upgrade virtualenv` install the virtual python environment

`mkdir tf` Create a working directory

`virtualenv --system-site-packages .` deploy the virtual env there

`source bin/activate` activate the virtual environment

`deactivate` deactivate the virtual environment

`pip install --upgrade tensorflow` install non cpu based tensor flow

# Running

```python
import tensorflow as tf

#build graph
a = tf.constant(1, name = "a")
b = tf.constant(2, name = "b")
c = tf.constant(3, name = "c")
d = tf.constant(4, name = "d")
mul = tf.multiply(a, b, name = "mul")
div = tf.div(c, d, name = "div")
addn = tf.add_n([mul, div], name = "addn")

numarr = tf.constant([1,2,3], name = "numarr")
sum_numarr = tf.reduce_sum(numarr, name = "sum_numarr"

#run graph
sess = tf.session()
sess.run(addn);
writer = tf.summary.FileWriter('./m2_example1', sess.graph)
writer.close()
sess.close()
```

`tensorboard --log-dir="m2_example1"` Run tensor board