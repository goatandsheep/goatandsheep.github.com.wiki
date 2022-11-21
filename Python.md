To run anything on Python, you'll need to install Python. [Install Python here](https://www.python.org/getit/).

`nonlocal x` / `global x`

## Frameworks

* Django: lots of packages specifically for Django
* Flask: light ([here's a full stack Python intro with Flask](https://github.com/realpython/discover-flask))
* [Tornado](https://www.reddit.com/r/hackitmac/wiki/tornado): light, async, functional, uses [lambdas](http://www.python-course.eu/lambda.php)

IDEs:

* [PyCharm](https://www.jetbrains.com/pycharm/): an IDE with Linting and ensures your project follows appropriate Python coding standards
     * [Pro version free for students](https://www.jetbrains.com/student/)

## Package Management

* [Install pip](https://pip.pypa.io/en/latest/installing/): necessary for Windows and some versions of python
     * Test by running `pip install virtualenv`
     * Make a file that lists your pip packages `requirements.txt`
          * Create: `pip freeze > requirements.txt`
          * Install the packages: `pip install -r requirements.txt`
* [PyPI](https://pypi.python.org/pypi): Python package manager that makes stuff easier, installed with `pip install package`
   * Note: for some versions above version 3, you need pip3
* [virtualenv](https://virtualenv.readthedocs.org/): creates a micro instance of python with its own pip packages, python version, etc. [here's a great doc explaining setup](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html#python-package-update-venv)

`python -m venv myvenv`

## Packages

* [PILlow](https://python-pillow.github.io/): simple image processing library. It is the successor to Python Imaging Library (PIL), so **DON'T USE PIL**
* [scikit-image](http://scikit-image.org/docs/stable/auto_examples/index.html): advanced image processing library
* [OpenCV](http://docs.opencv.org/2.4/doc/tutorials/tutorials.html): great for making intense image processing easy, machine learning. Also works with [Java](https://www.reddit.com/r/hackitmac/wiki/java), [C++](https://www.reddit.com/r/hackitmac/wiki/cpp), [C](https://www.reddit.com/r/hackitmac/wiki/c)
* [PyGame](http://pygame.org/hifi.html)
* [TensorFlow](https://www.tensorflow.org/versions/master/resources/faq.html#features-and-compatibility): Google's machine learning engine. It's in its infancy, but will probably become the new standard for machine learning. Also works with [C++](https://www.reddit.com/r/hackitmac/wiki/cpp)
* [scikit-learn](http://scikit-learn.org/stable/): machine learning algorithm