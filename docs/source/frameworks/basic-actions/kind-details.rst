.. _framework-kind-details:


Назви типу замовника (kindDetails)
==================================

Поруч з полем ``kind`` в об'єкті ``procuringEntity`` рамкової угоди вказується поле :ref:`KindDetails` з назвами типу замовника з довідника `organizations/kind.json <https://github.com/ProzorroUKR/standards/blob/master/organizations/kind.json>`_.

Поле ``kindDetails`` обов'язкове для рамкових угод, створених після дати, вказаної в константі ``KIND_DETAILS_REQUIRED_FROM``. Для рамкових угод, створених раніше, ``kindDetails`` не вимагається, в тому числі при їх редагуванні.

Якщо ``kindDetails`` не вказано, ми побачимо помилку:

.. http:example:: http/kind-details/framework-post-kind-details-required.http
   :code:

Значення ``title`` та ``title_en`` мають збігатися зі значеннями довідника для вказаного ``kind``:

.. http:example:: http/kind-details/framework-post-kind-details-invalid.http
   :code:

Успішне створення рамкової угоди з ``kindDetails``:

.. http:example:: http/kind-details/framework-post-kind-details.http
   :code:

При зміні ``kind`` необхідно змінити і ``kindDetails``.

Угоди (``agreements``) успадковують ``kindDetails`` з рамкової угоди. Якщо в рамковій угоді є лише ``kind``, ``kindDetails`` не успадковується.
