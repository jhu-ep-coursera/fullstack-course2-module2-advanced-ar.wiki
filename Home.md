# Frequently Asked Questions (FAQs) <br/> Course 2 - Module 2

---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

  - [Q: Person model was not updated with "has_one"](#q-person-model-was-not-updated-with-has_one)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

---

#### Q: Person model was not updated with "has_one"

After running:

```
rails g model personal_info height:float weight:float person:references
rake db:migrate
```

`PersonalInfo` class in `personal_info.rb` was created with the "belong_to".
But the previous `Person` class in `person.rb` was not updated with the "has_one" as it is shown in the video.

Why is that?

**A:** Actually, in the video the "has_one" wasn't updated either. You have to put that in yourself.
The reason is that ActiveRecord doesn't know if you want the other side to be a "has_one" or "has_many",
so it leaves it up to you to specify that end of the relationship.

The "belongs_to" will be the same whether it is a "has_one"" or "has_many".

**Additional References:**

* [Rails Guides - Active Record Associations](http://guides.rubyonrails.org/association_basics.html)

[Back To Top](#-frequently-asked-questions-faqs-br-course-2---module-2)

----