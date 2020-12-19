<h2>version 1.1 (2020-11-19)</h2>
<h4>Fix:</h4>
- Fix hang while execution

<h2>version 1.0 (2020-11-19)</h2>
<h4>Feature</h4>
- First Release
- Generate Serial number<br>
- Customable Serial Number</br>
- Direct config<br>
<pre>
$sn->setConfig([	
                        'length' => 5,
                        'segment' => '4',
                        'seperator' => '-',
                        'charset' => "123456789ABCDEFGH"
                    ])
		->generate();
</pre>