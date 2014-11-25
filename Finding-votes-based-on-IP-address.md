SELECT vote.date, vote.name as vote_movement, vote_data.value as ip, account_name.value as username, urls.value as article_url

FROM reddit_rel_vote_account_comment vote 

INNER JOIN (SELECT thing_id, value FROM reddit_data_account WHERE key = 'name') account_name ON vote.thing1_id = account_name.thing_id 

INNER JOIN reddit_thing_comment comment ON vote.thing2_id = comment.thing_id 

INNER JOIN (SELECT thing_id, value FROM reddit_data_comment WHERE key = 'link_id') comment_links ON comment.thing_id = comment_links.thing_id 

INNER JOIN (SELECT thing_id, value FROM reddit_data_rel_vote_account_comment WHERE key = 'ip' AND value IN (<insert IP addresses here>) vote_data ON vote.rel_id = vote_data.thing_id

INNER JOIN (SELECT thing_id, value FROM reddit_data_link WHERE key = 'url') urls ON comment_links.value::int = urls.thing_id

ORDER BY vote.date;