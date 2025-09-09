# Netflix Project 3 by Hamid

**Project Title**: Netflix
**Level**: Advance  
**Database**: Netflix_Project_3

## Project Overview
This project involves a comprehensive analysis of Netflix's movies and TV shows data using SQL. The goal is to extract valuable insights and answer various business questions based on the dataset. The following README provides a detailed account of the project's objectives, business problems, solutions, findings, and conclusions.

## Objectives
Analyze the distribution of content types (movies vs TV shows).
Identify the most common ratings for movies and TV shows.
List and analyze content based on release years, countries, and durations.
Explore and categorize content based on specific criteria and keywords.

**Table Creation**
```sql
--creating table netflix
drop table if exists netflix;
create table netflix
(
	show_id varchar(6),
	type varchar(10),	
	title varchar(150),
	director varchar(208),
	casts varchar(1000),
	country varchar(150),
	date_added varchar(50),
	release_year int,
	rating varchar(10),
	duration varchar(15),
	listed_in varchar(100),
	description	varchar(250)												
	
);
```
**EXPLORING DATA**
```sql
select * from netflix;
select count(*) from netflix;

select 
	distinct type
from netflix;
```

## BUSINESS PROBLEMS
**1. Count the Number of Movies vs TV Shows**
```sql
select 	
	type, count(*)
from 
	netflix
group by 1;
```
**2 Find the Most Common Rating for Movies and TV Shows**
```sql
select 
	type, rating
from
	(select
		type, rating, count(*), rank() over(partition by type order by count(*) desc) as ranking
	from
		netflix
	group by 1, 2) as t1
where 
	ranking = 1;
```
**3. List All Movies Released in a Specific Year (e.g., 2020)**
```sql
select * 
from 
	netflix
where 
	release_year = '2020' and type = 'Movie';
```

**4. Find the Top 5 Countries with the Most Content on Netflix**
```sql
select 
	unnest(string_to_array(country,',')) as new_table,
	count(show_id) as content_count
from netflix
group by 1 order by content_count desc limit 5;
```

**5. Identify the Longest Movie**
```sql
select * from netflix
where type = 'Movie' and duration = (select max(duration) from netflix);
```
**6. Find Content Added in the Last 5 Years**
```sql
select * 
from netflix
where 
	to_date(date_added, 'Month DD, YYYY') >= current_date - interval '5 years';
```
**7. Find All Movies/TV Shows by Director 'Rajiv Chilaka'**
```sql
select * from (select *, unnest(string_to_array(director, ',')) as directors from netflix) 
where director = 'Rajiv Chilaka';

select * from netflix
where director Ilike '%Rajiv Chilaka%';
```
**8. List All TV Shows with More Than 5 Seasons**
```sql
select 
	*
from netflix
where type = 'TV Show' and Split_Part(duration, ' ', 1)::numeric > 5 
```
**9. Count the Number of Content Items in Each Genre**
```sql
select * from netflix

select 
	unnest(string_to_array(listed_in,',')) as genre, 
	count(show_id) as content_count
from netflix
group by 1 order by 2 desc;
```
**10.Find each year and the average numbers of content release in India on netflix.**
```sql
select 
	extract(year from to_date(date_added, 'Month DD, YYYY')) AS year,
	count(*), 
	round(count(*)::numeric/(select count(*) from netflix where country = 'India')* 100, 2) as avg_per_year
from netflix
where country = 'India'
group by 1;
```
**11. List All Movies that are Documentaries**
```sql
select * 
from netflix
where listed_in Ilike '%documentaries%';
```
**12. Find All Content Without a Director**
```sql
SELECT * FROM NETFLIX
WHERE director is null
```
**13. Find How Many Movies Actor 'Salman Khan' Appeared in the Last 10 Years**
```sql
select * 
from netflix
where casts Ilike '%Salman Khan%' 
and release_year > extract(year from current_date) -  10
```
**14. Find the Top 10 Actors Who Have Appeared in the Highest Number of Movies Produced in India**
```sql
select 
	unnest(string_to_array(casts, ',')) as actors,
	count(*)
from netflix where country ilike '%india%'
group by 1 order by 2 desc limit 10;
```
**15. Categorize Content Based on the Presence of 'Kill' and 'Violence' Keywords**

```sql
with new_table
as (select *, 
		case
			when description ilike '%kill%'
			or
			description ilike '%violence%' then 'Bad Content'
			else 'Good Content'
		end category
	from netflix)
select category, count(*) from new_table
group by 1;
```

## END OF PROJECT



