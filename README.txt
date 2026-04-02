place_osm_id.csv 表示shengshixian数据集2024版的城市和openstreetmap数据中osm_id的对应关系

osm.json记录了中国大陆省、市、县三级行政区行政中心的属性（相比place_osm_id.csv多了新设立的和安县、和康县、岑岭县、两江新区，
大兴安岭地区的加格达奇区、松岭区、新林区、呼中区，少了金门县、渝北区、江北区、中朝共有

overpass.txt记录了查询出osm.json的overpass语句

"中朝共有""金门县""渝北区"（已被撤销）没有对应的osm_id
海北藏族自治州驻地为海晏县西海镇
"江北区"虽然已被撤销，但考虑到其有地名属性，因此存在osm_id

外部链接
https://www.shengshixian.com
https://wiki.openstreetmap.org/wiki/Zh-hans:Key:place:CN
https://overpass-turbo.eu