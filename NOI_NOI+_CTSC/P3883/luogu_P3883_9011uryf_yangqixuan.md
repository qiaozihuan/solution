## 题目分析

这题给了我们很多个定式，又给了我们棋局。棋一共有 $6\times8\times2\times8$ 种走法，乍一看走法似乎很多根本存不下，那怎么办呢？

这时候，我们就应该~打破苍穹~开动脑筋了。

容易发现，每个走法都一个字符串，那整个定式和棋局的走法都是一个大字符串，那我们可以拼接每一步走法，这样可以变成一个大字符串。那有人就问了，有时候走法是四个字符，有时是三个，怎么办？显然，我们可以对于只有三个的进行补齐。

然后我们对于定式建 AC 自动机

建好 AC 自动机后，我们可以在上面跑棋局，记录棋局到了哪几个节点，然后记录下来，最后按照 $fail$ 指针更新哪些到过，然后记录拥有的定式是哪几次之后排序即可。

这道题看似结束了，但是有几个细节，不然会 TLE 或者 WA！

首先，一定要在读取名字前加 `cin.ignore(numeric_limits<streamsize>::max(), '\n');` 不然读取的换行会有问题，会导致读取的名字有问题，至于结果，请看[提交记录](https://www.luogu.com.cn/record/304573747)。
其次，对于字符串的相加，一定要用 `+=` 而非加号，不然的话你最后几个点会 TLE，会达到 $6.2s$。如果你用的是 `+=` ，最后几个点跑的时间一秒都不到！

接下来，上代码。

::::info[CODE]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2010,L=8e5+10;
map<char,int>ma;
string name[N];
vector<int>has;
struct trie {
	int son[L][24],fail[L],end[L],go[L],cnt=0;
	vector<int>adj[L];
	void insert(string s,int tme) {
		int u=0;
		for(int i=0;i<s.size();i++) {
			if(son[u][ma[s[i]]]==0)son[u][ma[s[i]]]=++cnt;
			u=son[u][ma[s[i]]];
		}
		end[u]=tme;
	}
	void getfail() {
		queue<int>q;
		for(int i=0;i<24;i++) {
			if(son[0][i]!=0) {
				fail[son[0][i]]=0;
				q.push(son[0][i]);
			}
			else
			son[0][i]=0;
		}
		while(!q.empty()) {
			int u=q.front();
			q.pop();
			for(int i=0;i<24;i++) {
				if(son[u][i]!=0) {
					fail[son[u][i]]=son[fail[u]][i];
					q.push(son[u][i]);
				}
				else
				son[u][i]=son[fail[u]][i];
			}
		}
	}
	void tag(string s) {
		int u=0;
		for(int i=0;i<s.size();i++) {
			u=son[u][ma[s[i]]];
			go[u]=1;
		}
	}
	void add_edge() {
		for(int i=1;i<=cnt;i++)adj[fail[i]].push_back(i);
	}
	void dfs(int u) {
		for(int v:adj[u]) {
			dfs(v);
			go[u]=go[u]|go[v]; 
		}
		if(go[u]&&end[u])has.push_back(end[u]);
	}
}AC;
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	ma['K']=0;
	ma['Q']=1;
	ma['B']=2;
	ma['N']=3;
	ma['R']=4;
	ma['P']=5;
	ma['a']=6;
	ma['b']=7;
	ma['c']=8;
	ma['d']=9;
	ma['e']=10;
	ma['f']=11;
	ma['g']=12;
	ma['h']=13;
	ma['1']=14;
	ma['2']=15;
	ma['3']=16;
	ma['4']=17;
	ma['5']=18;
	ma['6']=19;
	ma['7']=20;
	ma['8']=21;
	ma['x']=22;
	ma['@']=23;
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++) {
		int k;
		cin>>k;
		string s;
		s.clear();
		name[i].clear();
		cin.ignore(numeric_limits<streamsize>::max(), '\n');
		getline(cin,name[i]);
		for(int j=1;j<=k;j++) {
			string s2;
			cin>>s2;
			while(s2.size()<4)s2+='@';
			s+=s2;
		}
		AC.insert(s,i);
	}
	AC.getfail();
	string s;
	s.clear();
	for(int i=1;i<=m;i++) {
		string s2;
		cin>>s2;
		while(s2.size()<4)s2+='@';
		s+=s2;
	}
	AC.tag(s);
	AC.add_edge();
	AC.dfs(0);
	sort(has.begin(),has.end());
	for(int w:has)cout<<name[w]<<endl;
}
```
::::
