Welcome to the rdf-cc421-pc1 wiki!

"""
REMARK 1 :
    from rdflib import Graph
    g = Graph()
    g.parse('dicom.owl')
    q =
    [poner 3 comillas] SELECT ?c WHERE { ?c rdf:type owl:Class .
           FILTER (!isBlank(?c)) } [poner 3 comillas]

    qres = g.query(q)

"""


"""
REMARK 2 :
    weighted rating IMDB (WR) = (v ÷ (v+m)) × R + (m ÷ (v+m)) × C

    Where:

    R = average for the movie (mean) = (Rating)
    v = number of votes for the movie = (votes)
    m = minimum votes required to be listed in the Top 250 (currently 25,000)
    C = the mean vote across the whole report
"""


"""
REMARK 3 :
    References :
        RDF 1.1 Turtle : https://www.w3.org/TR/turtle/
        FOAF specification : http://xmlns.com/foaf/spec/
        rdflib.graph.Graph : https://rdflib.readthedocs.io/en/stable/apidocs/rdflib.html#rdflib.graph.Graph
        IMDB roles : https://imdbpy.readthedocs.io/en/latest/usage/role.html
        SPARQL Query Language for RDF : https://www.w3.org/TR/rdf-sparql-query/#modDistinct
        Querying with SPARQL : https://rdflib.readthedocs.io/en/stable/intro_to_sparql.html
        Working with SPARQL : https://rdfextras.readthedocs.io/en/latest/working_with.html
"""