## Dictionary section

file [[traslate.xml|file translate.xml]] has dictionary section, where tag [[local|file translate tag local]] has attribute name for a word in [[parent language|language parent]] and this tag value is as word in [[local language|language local]]

For example:

    <?xml version="1.0"?>
    <language>
        <include>
            <file>url1</file>
            <file>url2</file>
        <include>
        <dictionary>
            <local name="undefined">неопределенное</local>
            <local name="inpossible">невозможно</local>
        </dictionary>
    <language>