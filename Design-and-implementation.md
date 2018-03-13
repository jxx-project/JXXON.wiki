Object mapping in code is easiest by using minimum getter and setter templates, linking properties to their JSON names.

## Circumventing class member template partial specialization

The objective above would easiest be met using partial template specialization. As this not available for class member functions in C++, however, the use of "internal" namespace level property accessor functor classes helps shifting the problem to class templates, where partial template specialization is available.

## Class diagram

![JXXON class diagram](https://github.com/jxx-project/JXXON/blob/master/docs/class-diagram.png)

## Are shared pointers evil?

Absolutely! [*Mistake # 1 : Using a shared pointer where an unique pointer suffices !!!*](http://www.acodersjourney.com/2016/05/top-10-dumb-mistakes-avoid-c-11-smart-pointers/) is one of the most to-the-point statements I've ever read about this topic. I do share the author's view, that in (at least) 90% of the cases pointer targets are not actually shared. Most likely `JXXON::Json` serialized classes are no exception to that rule. So should JXXON be nice and use unique_ptr to represent nullable properties?

The author concludes: "*Recommendation – By default, you should use a unique_ptr. If a requirement comes up later to share the resource ownership, you can always change it to a shared_ptr.*"

There is a subtle possibilty of misunderstang the last sentence, though. You can't change an *existing* unique_ptr *instance* in place to become shared. Instead, converting a unique_ptr into a new shared_ptr object will take away ownership from the original pointer. And turn the origin into a null pointer. In case of (de)serializable object hierarchies this means, that creating a shared pointer alias to a property inside one hierarchy into another hierarchy would result in the origin losing the property or the corresponding subtree! I strongly doubt, that this is is what you expect or want to happen in these cases.

Another consequence of using unique_ptr as serializable class members would be the need for copy constructors and assignment operators performing recursive deep copies. Also not sure that you would favor doing this for basically every class containing nullable members. That's why I have chosen not to be nice, but to attribute more weight to the 10% than to the 90%. Nullable properties are implemented by shared_ptr in `JXXON::Json`. Always using make_shared to create them. Promised!
