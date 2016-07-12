> import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.*;
import org.apache.hadoop.mapred.*;


public class MaxTemperature
{	
	public static void main(String args[]) throws Exception
	{
	    JobConf conf = new JobConf(MaxTemperature.class);
	    conf.setJobName("Maximum Temperature");

	    conf.setOutputKeyClass(Text.class);
	    conf.setOutputValueClass(IntWritable.class);

	    conf.setMapperClass(MaxTemperatureMapper.class);
	    conf.setReducerClass(MaxTemperatureReducer.class);
	    conf.setInputFormat(TextInputFormat.class);
	    conf.setOutputFormat(TextOutputFormat.class);

	    FileInputFormat.setInputPaths(conf, new Path(args[0]));
	    FileOutputFormat.setOutputPath(conf, new Path(args[1]));

	    JobClient.runJob(conf);
	}
}
*******************************************************************************************************************************
import  java.io.IOException;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.mapred.*;

public class MaxTemperatureMapper extends MapReduceBase implements Mapper <LongWritable, Text, Text, IntWritable> 
{
	private static final int MISSING =9999;
	public void map(LongWritable key, Text value, OutputCollector<Text, IntWritable> output, Reporter reporter)
throws IOException {
		int airTemperature ;
		String line =value.toString();
		String year = line.substring(15,19);
		if(line.charAt(87)== '+')
		{
			airTemperature = Integer.parseInt(line.substring(88,92));
		}
		else
		{
			airTemperature = Integer.parseInt(line.substring(87,92));
		}
		String quality =line.substring(92,93);
		if(airTemperature != MISSING && quality.matches("[01459]"))
		{
			output.collect(new Text(year),new IntWritable(airTemperature));
			
		}
	}
*******************************************************************************************************************************************
import  java.io.IOException;
import java.util.Iterator;

import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapred.*;

public class MaxTemperatureReducer extends MapReduceBase implements Reducer <Text,IntWritable,Text,IntWritable>
{
 public void reduce(Text key,Iterator <IntWritable> values,OutputCollector<Text, IntWritable> output, Reporter report)throws IOException
 {
	 int maxValue =Integer.MIN_VALUE;
	 while(values.hasNext())
	 {
		int value = values.next().get();
		maxValue = Math.max(value, maxValue);
	 }
	 output.collect(key, new IntWritable(maxValue));
	 
 }
	
}

