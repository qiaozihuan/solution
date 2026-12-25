## 题意

题目大概是在模拟请求转发（？）。大概来说就是给出 $n$ 个请求与字符串的对应关系，还有 $m$ 次请求，要求对于每次请求都找到对应的字符串和网址附带的参数。

值得注意的是请求去掉了域名和端口，而且每一段都可能是正则表达式，在请求的末尾可能附带一些参数。输出的时候也要输出参数和与正则表达式匹配的参数。

总之本人实力有限，更详细的信息请看题面。

## 题解

大模拟太好写了！！

### Part 1 请求结构体预处理

注意题目中的请求有以下几个成员：

- 由若干字符 `/` 分隔的字符串组成的路径，在我的代码中用 `para1` 表示。如 `/problem/P11718` 就由两个字符串组成：`problem` 和 `P11718`。注意正则表达式在此处不进行处理。
- 由若干参数组成的参数列表，在我的代码中用 `para2` 表示。如 `gender=male&birthyear=1990` 里面有两个参数：`gender` 的值为 `male`，`birthyear` 的值为 `1990`。
- 该请求对应的字符串（题目称呼为 `action`），在我的代码中用 `action` 表示。如 `userShow`。

在请求预处理中，参数列表那一项留空。这是给后面的请求处理预留的。

对于样例中的第三行和第四行描述的关系：
```
/user/:id/show
userShow
```
我们预处理处理出来的请求各成员如下：
- `para1`：由三个字符串组成：`user`，`:id`，`show`。
- `para2`：留空。
- `action`：`userShow`。

用结构体表示如下：
```cpp
struct sentence{
	vector<string> para1;
	map<string,vector<string>> para2;
	string action;
};
```

### Part 2 请求trie树预处理

处理这一部分这是因为每次查询时暴力匹配可能超时。因此我们需要把前缀相同的路径合并，然后从根往叶子走匹配路径。不难想到 trie 树。

把路径中的单个字符串当做一个元素建成 trie 树。路径到头了后进行标记，标记走到这里对应的字符串（即 `action`）是什么。

到这里我们需要把普通字符串和正则表达式分开，这还是出于时间复杂度的考虑：判断路径能否匹配正则表达式需要一个一个枚举，但是判断路径能否匹配普通字符串只需要把字符串放到 `map` 里面判断。数据范围里写明最多有 $50$ 个正则表达式，所以暴力匹配正则表达式复杂度是正确的；但是 trie 树中的普通字符串可能有 $20000$ 个，一个一个匹配的话会超时。

在我的代码中，我使用 `trie1` 表示 trie 树的普通字符串部分，`trie2` 表示正则表达式部分。

比如说我们有如下路径（先不用管 `action` 字段）：
```
/user/p1/p2
/user/w/t
/user/lll
/user/admin/zzz/hhh
/file/h1
/:white
/user/:uid
```
建出来的 trie 树可能长这样：

![trie1](https://cdn.luogu.com.cn/upload/image_hosting/4zk7r6r7.png?x-oss-process=image/resize,m_lfit,h_400,w_800)

上图是 `trie1`。

![trie2](https://cdn.luogu.com.cn/upload/image_hosting/vonfg5j1.png?x-oss-process=image/resize,m_lfit,h_400,w_800)

上图是 `trie2`。

同时我们可以在路径的终止节点放上该路径对应的字符串（即 `action`）。

### Part 3 正则表达式匹配

本来这里有很长一串的，但是我们有 `std::regex` 了。

我们可以使用 `regex` 来保存一个正则表达式，并且用 `regex_match(a,b)` 来判断字符串 `a` 是否符合正则表达式 `b`。

在代码中，我使用 `regs` 来保存正则表达式名对应的正则表达式。

### Part 4 查询

列出我们需要查询的东西：

- 请求对应的字符串（即 `action`）。
- 请求的参数列表。
- 与正则表达式匹配的字符串列表。

为此，我们可以先把请求的路径和参数列表分离，分别存到 `para1` 和 `para2` 中（之前结构体的 `para2` 就是为参数列表预留的）。然后将路径与建出的 trie 树，匹配，在树上移动的过程中处理出于正则表达式匹配的字符串列表。

例如对于第一组样例的第二个询问：
1. 分离出来路径分别是字符串 `user`，`123`，`show`，参数列表是 `avatar` 对应 `true`。
2. 在之前的 `trie` 树上找到 `user`，`:id`，`show`，对应的 `action` 是 `userShow`。且与正则表达式名 `id` 匹配的字符串是 `123`。

### Part 5 输出

看看我们有什么：

- `action`。
- 原请求的参数列表。
- 正则表达式匹配的字符串。

那很好办了。我们把正则表达式匹配的字符串也写成参数列表的形式，然后和原请求的参数列表合并。

在我的代码中，我使用的是 `map`，然后把同参数名的参数值存入一个 `vector` 中。这样做的好处是写合并很方便。注意合并顺序是正则表达式匹配的字符串在前，原请求的参数列表在后。

如果在 trie 树上没有找到对应路径，输出 `404 Not Found` 即可。

### Part 6 代码

```cpp
#include<iostream>
#include<vector>
#include<regex>
#include<map>
#include<algorithm>
using namespace std;
map<string,regex> regs;
struct sentence{
	vector<string> para1;
	map<string,vector<string>> para2;
	string action;
	sentence(){}
	sentence(const string &s,const string &_a):action(_a){
		string before_que,after_que;
		auto t=s.find('?');
		if(t==s.npos){
			before_que=s;
		} else{
			before_que=string(s.begin(),s.begin()+t);
			after_que=string(s.begin()+t+1,s.end());
		}
		for(int i=0,siz=before_que.size();i<siz;i++){
			if(before_que[i]=='/'){
				para1.push_back(string());
				continue;
			}
			para1.back()+=before_que[i];
		}
		if(after_que.size()){
			string t1,t2;
			string * it=&t1;
			for(int i=0,siz=after_que.size();i<siz;i++){
				if(after_que[i]=='='){
					it=&t2;
					continue;
				} else if(after_que[i]=='&'){
					it=&t1;
					para2[t1].push_back(t2);
					t1.clear();
					t2.clear();
				} else{
					it->push_back(after_que[i]);
				}
			}
			para2[t1].push_back(t2);
		}
	}
	void print() const{
		cout << "Request matches action \"" << action << "\" with parameters {";
		for(auto it=para2.begin();it!=para2.end();it++){
			if(it!=para2.begin()){
				cout << ',';
			}
			vector<string> sth=it->second;
//			sort((it->second).begin(),(it->second).end());
			cout << "\"" << it->first << "\":";
			if((it->second).size()==1){
				cout << "\"" << (it->second)[0] << "\"";
			} else{
				cout << "[";
				for(auto it2=sth.begin();it2!=sth.end();it2++){
					if(it2!=sth.begin()){
						cout << ',';
					}
					cout << "\"" << *it2 << "\"";
				}
				cout << "]";
			}
		}
		cout << "}\n";
	}
}sens[200001];
map<string,int> trie1[1000001],trie2[1000001];
int tcnt=1;
string val[1000001];
int insert(const vector<string> &v,const string &_val=string()){
	int rt=1;
	for(auto &sth:v){
		map<string,int> * trie=(sth[0]==':'?trie2:trie1);
		if(trie[rt].find(sth)!=trie[rt].end()){
			rt=trie[rt][sth];
		} else{
			rt=(trie[rt][sth]=++tcnt);
			val[tcnt]=sth;
		}
	}
	if(_val.size()){
		val[rt]=_val;
	}
	return rt;
}
pair<int,map<string,vector<string>>> query(const vector<string> &v){
	map<string,vector<string>> res;
	int rt=1;
	for(auto &sth:v){
		bool flag=false;
		if(trie1[rt].find(sth)!=trie1[rt].end()){
			flag=true;
			rt=trie1[rt][sth];
			continue;
		}
		for(auto &lv:trie2[rt]){
			if(regex_match(sth,regs[lv.first])){
				flag=true;
				rt=lv.second;
				if(lv.first[0]==':'){
					res[string(lv.first.begin()+1,lv.first.end())].push_back(sth);
				}
				break;
			}
		}
		if(!flag)	return make_pair(-1,map<string,vector<string>>());
	}
	return make_pair(rt,res);
}
int n,m;
string s1,s2;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	int T;
	cin >> T;
	for(int _=1;_<=T;_++){
		cin >> n;
		for(int i=1;i<=n;i++){
			cin >> s1 >> s2;
			sens[i]=sentence(s1,s2);
			insert(sens[i].para1,sens[i].action);
		}
		cout << "Case #" << _ << ":\n";
		while(cin >> s1){
			if(isdigit(s1[0])){
				m=stoi(s1);
				break;
			} else{
				cin >> s2;
				regs[':'+s1]=regex(s2);
			}
		}
		while(m--){
			cin >> s1;
			sentence tmp(s1,string());
			auto res=query(tmp.para1);
			if(res.first==-1){
				cout << "404 Not Found\n";
				continue;
			}
			tmp.action=val[res.first];
			for(auto &sth:res.second){
				for(auto &ssth:tmp.para2[sth.first]){
					sth.second.push_back(ssth);
				}
				tmp.para2[sth.first]=sth.second;
			}
			tmp.print();
		}
		for(int i=1;i<=tcnt;i++){
			trie1[i].clear();
			trie2[i].clear();
			val[i].clear();
		}
		regs.clear();
		tcnt=1;
	}
	return 0;
}
```

## tips

1. 输入时如果不想记录有多少个正则表达式，可以不定行读入，由于正则表达式名不能含数字，往下读表达式名读到的第一个数字一定就是 $m$。
2. 输出时注意逗号的问题，字典的最后一项、列表的最后一项的末尾是没有逗号的。
3. trie 树的大小应该开大一些，但是如果开到 $2 \times 10^6$ 会超出空间限制。
4. 虽然输出字典时按照参数名的字典序排序，但是输出同参数名的多个参数值时要按照参数值出现的次序排序，不要按字典序排序。
