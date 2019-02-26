WAVEWATCH III &trade; is a community framework that includes the latest scientific advancements in the field of wind-wave modeling and dynamics. 

The core of the framework consists of the WAVEWATCH III<sup>&reg;</sup> third-generation wave model, developed at NOAA/NCEP in the spirit of the WAM model (WAMDIG 1988, Komen <I>et al</I>, 1994), which evolved from WAVEWATCH (Delft: Tolman 1989, 1991a), and WAVEWATCH II (NASA Goddard: Tolman, 1992). WAVEWATCH III<sup>&reg;</sup> differs from its predecessors in many important points such as governing equations, model structure, numerical methods and physical parameterizations.

WAVEWATCH III<sup>&reg;</sup> solves the random phase spectral action density balance equation for wavenumber-direction spectra. The implicit assumption of this equation is that properties of medium (water depth and current) as well as the wave field itself vary on time and space scales that are much larger than the variation scales of a single wave. The model includes options for shallow-water (surf zone) applications, as well as wetting and drying of grid points. Propagation of a wave spectrum can be solved using regular (rectilinear or curvilinear) and unstructured (triangular) grids.

For more detailed information:

[[Physics]]

[[Numerics]]

[Google Scholar](https://scholar.google.com/scholar?hl=en&as_sdt=0,21&q=%22wavewatch+III%22&scisbd=1){:target="_blank"}

<a target="_blank" href=https://scholar.google.com/scholar>Target blank</a>

[go](https://scholar.google.com/scholar:target="_blank"}

<a href="http://www.google.com" target="blank">google</a>

showdown.extension('targetlink', function() {
  return [{
    type: 'lang',
    regex: /\[((?:\[[^\]]*]|[^\[\]])*)]\([ \t]*<?(.*?(?:\(.*?\).*?)?)>?[ \t]*((['"])(.*?)\4[ \t]*)?\)\{\:target=(["'])(.*)\6}/g,
    replace: function(wholematch, linkText, url, a, b, title, c, target) {

      var result = '<a href="' + url + '"';

      if (typeof title != 'undefined' && title !== '' && title !== null) {
        title = title.replace(/"/g, '&quot;');
        title = showdown.helper.escapeCharacters(title, '*_', false);
        result += ' title="' + title + '"';
      }

      if (typeof target != 'undefined' && target !== '' && target !== null) {
        result += ' target="' + target + '"';
      }

      result += '>' + linkText + '</a>';
      return result;
    }
  }];
});