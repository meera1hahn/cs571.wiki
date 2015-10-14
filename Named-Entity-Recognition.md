	public double getF1(NERNode[] gold, NERNode[] sys){ //the quiz description said to return the F1 score
	    int count = 0;
	    for(int j = 0; j < sys.length; j++){
	        if(sys[j].getNamedEntityTag().equals(gold[j].getNamedEntityTag())) 
	                       count++;
	    }
	    double recall = 100d * count/gold.length;
	    double precision = 100d * count/sys.length;
	    if ((recall + precision) == 0) return 0;
	    return 2 * ((recall * precision) / (recall + precision));
	}