| Type | Key | Value | New | validate |
| bool | bool1 | **2342423423423** | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><font color="#3465a4">null</font>
</pre>

 |
| integer | int1 | **2342423423423** | _2342423423423_ | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>int</small> <font color="#4e9a06">2342423423423</font>
</pre>

 |
| number | number1 | **2342423423423** | _2342423423423_ | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>float</small> <font color="#f57900">2342423423423</font>
</pre>

 |
| string | string1 | **2342423423423** | _2342423423423_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'2342423423423'</font> _(length=13)_
</pre>

 |
| text | text2 | **2342423423423** | _2342423423423_ | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'2342423423423'</font> _(length=13)_
</pre>

 |
| phone | phone1 | **2342423423423** | _423_ | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'423'</font> _(length=3)_
</pre>

 |
| phone | phone2 | **123-456-7890** | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">''</font> _(length=0)_
</pre>

 |
| phone | phone3 | **dadgfdg sdgdfgdf** | _dadgfdg sdgdfgdf_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'dadgfdg sdgdfgdf'</font> _(length=16)_
</pre>

 |
| phone | phone4 | **123 1234** | _123 1234_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'123 1234'</font> _(length=8)_
</pre>

 |
| email | email1 | **2342423423423** | _2342423423423_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'2342423423423'</font> _(length=13)_
</pre>

 |
| email | email2 | **lasellers@** | _lasellers@_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'lasellers@'</font> _(length=10)_
</pre>

 |
| email | email3 | **l @g.c** | _l @g.c_ | -INVALID- | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">'l @g.c'</font> _(length=6)_
</pre>

 |
| email | email4 | **lasellers@gmail.com** | +VALID+ | 

<pre class="xdebug-var-dump" dir="ltr"><small>/home/vagrant/php7/form-helpers/index.php:36:</small><small>string</small> <font color="#cc0000">''</font> _(length=0)_
</pre>

 |