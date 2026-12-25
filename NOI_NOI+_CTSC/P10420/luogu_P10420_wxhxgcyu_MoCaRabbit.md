SAM 板子。

插入完毕之后 dfs 一遍可以将 SAM 每个节点所表示的字符串的出现次数求出来。

SAM 上的每个节点都代表长度在 $(\operatorname{len}_{\operatorname{fa}_u},\operatorname{len}_{u}]$ 的字符串。

所以这个结点对答案的贡献就是 $\operatorname{len}_{u}-\operatorname{len}_{\operatorname{fa}_u}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
string s;
int ch[2000010][26],fa[2000010],len[2000010],siz[2000010];
int lst=1,idx=1;
long long ans[1000010];
inline void insert(int x){
	int p=++idx;
	siz[p]=1,len[p]=len[lst]+1;
	int q=lst;
	while(q && !ch[q][x]) ch[q][x]=p,q=fa[q];
	if(!q) fa[p]=1;
	else{
		int t=ch[q][x];
		if(len[q]+1==len[t]) fa[p]=t;
		else{
			int c=++idx;
			len[c]=len[q]+1,fa[c]=fa[t];
			for(int k=0;k<26;k++) ch[c][k]=ch[t][k];
			while(q && ch[q][x]==t) ch[q][x]=c,q=fa[q];
			fa[t]=fa[p]=c;
		}
	}
	lst=p;
}
vector<int>e[2000010];
inline void dfs(int x){
	for(int i=0;i<e[x].size();i++) dfs(e[x][i]),siz[x]+=siz[e[x][i]];
    if(x!=1) ans[siz[x]]+=len[x]-len[fa[x]];
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>s;
	for(int i=0;i<s.size();i++) insert(s[i]-'a');
	for(int i=2;i<=idx;i++) e[fa[i]].push_back(i);
	dfs(1);
    for(int i=1;i<=s.size();i++) cout<<ans[i]<<"\n";
	return 0;
} 
```
