新建类
<pre style='color:#000000;background:#ffffff;'><span style='color:#800000; font-weight:bold; '>package</span> com<span style='color:#808030; '>.</span>heroku<span style='color:#808030; '>.</span>utils<span style='color:#800080; '>;</span>

<span style='color:#800000; font-weight:bold; '>import</span> java<span style='color:#808030; '>.</span>util<span style='color:#808030; '>.</span>ArrayList<span style='color:#800080; '>;</span>
<span style='color:#800000; font-weight:bold; '>import</span> java<span style='color:#808030; '>.</span>util<span style='color:#808030; '>.</span>Collection<span style='color:#800080; '>;</span>
<span style='color:#800000; font-weight:bold; '>import</span> java<span style='color:#808030; '>.</span>util<span style='color:#808030; '>.</span><span style='color:#797997; '>Iterator</span><span style='color:#800080; '>;</span>
<span style='color:#800000; font-weight:bold; '>import</span> java<span style='color:#808030; '>.</span>util<span style='color:#808030; '>.</span>List<span style='color:#800080; '>;</span>
<span style='color:#800000; font-weight:bold; '>import</span> java<span style='color:#808030; '>.</span>util<span style='color:#808030; '>.</span>ListIterator<span style='color:#800080; '>;</span>

<span style='color:#800000; font-weight:bold; '>import</span> javax<span style='color:#808030; '>.</span>validation<span style='color:#808030; '>.</span>Valid<span style='color:#800080; '>;</span>

<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>class</span> ValidList<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> <span style='color:#800000; font-weight:bold; '>implements</span> List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> <span style='color:#800080; '>{</span>

	@Valid
	<span style='color:#800000; font-weight:bold; '>private</span> List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> list<span style='color:#800080; '>;</span>

	<span style='color:#800000; font-weight:bold; '>public</span> ValidList<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>this</span><span style='color:#808030; '>.</span>list <span style='color:#808030; '>=</span> <span style='color:#800000; font-weight:bold; '>new</span> ArrayList<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span><span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	<span style='color:#800000; font-weight:bold; '>public</span> ValidList<span style='color:#808030; '>(</span>List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> list<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>this</span><span style='color:#808030; '>.</span>list <span style='color:#808030; '>=</span> list<span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	<span style='color:#696969; '>// Bean-like methods, used by javax.validation but ignored by JSON parsing</span>

	<span style='color:#800000; font-weight:bold; '>public</span> List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> getList<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>void</span> setList<span style='color:#808030; '>(</span>List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> list<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>this</span><span style='color:#808030; '>.</span>list <span style='color:#808030; '>=</span> list<span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	<span style='color:#696969; '>// List-like methods, used by JSON parsing but ignored by javax.validation</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> int size<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>size<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> isEmpty<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>isEmpty<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> add<span style='color:#808030; '>(</span>E e<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>add<span style='color:#808030; '>(</span>e<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>void</span> add<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> E element<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		list<span style='color:#808030; '>.</span>add<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> element<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> addAll<span style='color:#808030; '>(</span>Collection<span style='color:#808030; '>&lt;</span><span style='color:#800080; '>?</span> <span style='color:#800000; font-weight:bold; '>extends</span> E<span style='color:#808030; '>></span> c<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>addAll<span style='color:#808030; '>(</span>c<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> addAll<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> Collection<span style='color:#808030; '>&lt;</span><span style='color:#800080; '>?</span> <span style='color:#800000; font-weight:bold; '>extends</span> E<span style='color:#808030; '>></span> c<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>addAll<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> c<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>void</span> clear<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		list<span style='color:#808030; '>.</span>clear<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> contains<span style='color:#808030; '>(</span><span style='color:#797997; '>Object</span> o<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>contains<span style='color:#808030; '>(</span>o<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> containsAll<span style='color:#808030; '>(</span>Collection<span style='color:#808030; '>&lt;</span><span style='color:#800080; '>?</span><span style='color:#808030; '>></span> c<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>containsAll<span style='color:#808030; '>(</span>c<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> E get<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>get<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> int <span style='color:#800000; font-weight:bold; '>indexOf</span><span style='color:#808030; '>(</span><span style='color:#797997; '>Object</span> o<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span><span style='color:#800000; font-weight:bold; '>indexOf</span><span style='color:#808030; '>(</span>o<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#797997; '>Iterator</span><span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> iterator<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>iterator<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> int <span style='color:#800000; font-weight:bold; '>lastIndexOf</span><span style='color:#808030; '>(</span><span style='color:#797997; '>Object</span> o<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span><span style='color:#800000; font-weight:bold; '>lastIndexOf</span><span style='color:#808030; '>(</span>o<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> ListIterator<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> listIterator<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>listIterator<span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> ListIterator<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> listIterator<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>listIterator<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> remove<span style='color:#808030; '>(</span><span style='color:#797997; '>Object</span> o<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>remove<span style='color:#808030; '>(</span>o<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> E remove<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>remove<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> removeAll<span style='color:#808030; '>(</span>Collection<span style='color:#808030; '>&lt;</span><span style='color:#800080; '>?</span><span style='color:#808030; '>></span> c<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>removeAll<span style='color:#808030; '>(</span>c<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>boolean</span> retainAll<span style='color:#808030; '>(</span>Collection<span style='color:#808030; '>&lt;</span><span style='color:#800080; '>?</span><span style='color:#808030; '>></span> c<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>retainAll<span style='color:#808030; '>(</span>c<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> E set<span style='color:#808030; '>(</span>int <span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> E element<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>set<span style='color:#808030; '>(</span><span style='color:#797997; '>index</span><span style='color:#808030; '>,</span> element<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> List<span style='color:#808030; '>&lt;</span>E<span style='color:#808030; '>></span> subList<span style='color:#808030; '>(</span>int fromIndex<span style='color:#808030; '>,</span> int toIndex<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span>subList<span style='color:#808030; '>(</span>fromIndex<span style='color:#808030; '>,</span> toIndex<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#797997; '>Object</span><span style='color:#808030; '>[</span><span style='color:#808030; '>]</span> <span style='color:#800000; font-weight:bold; '>toArray</span><span style='color:#808030; '>(</span><span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span><span style='color:#800000; font-weight:bold; '>toArray</span><span style='color:#808030; '>(</span><span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

	@Override
	<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#808030; '>&lt;</span>T<span style='color:#808030; '>></span> T<span style='color:#808030; '>[</span><span style='color:#808030; '>]</span> <span style='color:#800000; font-weight:bold; '>toArray</span><span style='color:#808030; '>(</span>T<span style='color:#808030; '>[</span><span style='color:#808030; '>]</span> a<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
		<span style='color:#800000; font-weight:bold; '>return</span> list<span style='color:#808030; '>.</span><span style='color:#800000; font-weight:bold; '>toArray</span><span style='color:#808030; '>(</span>a<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>
	<span style='color:#800080; '>}</span>

<span style='color:#800080; '>}</span>
</pre>

Controller中

<pre style='color:#000000;background:#ffffff;'>@Controller
<span style='color:#800000; font-weight:bold; '>public</span> <span style='color:#800000; font-weight:bold; '>class</span> TestContreller <span style='color:#800080; '>{</span>

	@RequestMapping<span style='color:#808030; '>(</span>value <span style='color:#808030; '>=</span> <span style='color:#800000; '>"</span><span style='color:#0000e6; '>createtable</span><span style='color:#800000; '>"</span><span style='color:#808030; '>,</span> method <span style='color:#808030; '>=</span> RequestMethod<span style='color:#808030; '>.</span>POST<span style='color:#808030; '>)</span>
	<span style='color:#800000; font-weight:bold; '>public</span> Map<span style='color:#808030; '>&lt;</span><span style='color:#797997; '>String</span><span style='color:#808030; '>,</span> <span style='color:#797997; '>Object</span><span style='color:#808030; '>></span> createtable<span style='color:#808030; '>(</span>@RequestBody @Valid ValidList<span style='color:#808030; '>&lt;</span>UDemo<span style='color:#808030; '>></span> uDemoList<span style='color:#808030; '>,</span>
			BindingResult bindingResult<span style='color:#808030; '>)</span> <span style='color:#800080; '>{</span>
             <span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span>
             <span style='color:#800000; font-weight:bold; '>return</span> <span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#808030; '>.</span><span style='color:#800080; '>;</span>

<span style='color:#800080; '>}</span>
</pre>