# Solution

为什么这样一道典题还有贡献题解的空间，有点抽象。

首先，自然的想法是设 $dp_{i}$ 表示长度为 $i$ 的前缀能不能被理解。建立所有单词的反序的字典树，然后把长度为 $i$ 的前缀倒着在 Trie 树上做匹配，就知道这个前缀的每个后缀是不是一个可以理解的单词，知道动态规划能否转移。时间复杂度 $O(|S|\sum|T|)$，很显然无法通过加强版。

考虑换个做法，正着做。很显然要建立 ACAM，然后有 ACAM 的性质，我们在上面跑匹配，我们会匹配以 $i$ 结尾的前缀的最长的后缀，其他可能的后缀可以不断跳 border。因此我们可以不断跳 fail，看一看这个结点是否有标记，就知道可能转移的后缀长度了。不过复杂度还是 $O(|S|\sum|T|)$。

考虑到每个单词很短，那么我们可以状压一下，这样我们可以知道哪些长度可以转移。而且，我们只关心离当前最近的 $20$ 个位置的状态，因此甚至不需要 DP 数组，直接状压记录最后几个的状态即可。这样可以做到 $O(\sum |T|)$。

本题要注意读写效率。

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e6+10;
int n,m,tot,sum[1000+10],tr[1000+10][27],fail[1000+10];
void insert(string S) {
	int u=0;
	for(auto ch:S) {
		if(tr[u][ch-'a']==0) tr[u][ch-'a']=++tot;
		u=tr[u][ch-'a'];
	}
	sum[u]|=(1<<S.size());
	return ;
}
void build(void) {
	queue<int> q;
	ffor(i,0,25) if(tr[0][i]) q.push(tr[0][i]);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		sum[u]|=sum[fail[u]];
		ffor(i,0,25) if(tr[u][i]) q.push(tr[u][i]),fail[tr[u][i]]=tr[fail[u]][i];
		else tr[u][i]=tr[fail[u]][i];
	}
	return ;
}
char S[MAXN];
int solve() {
	scanf("%s",S);
	int len=strlen(S),ans=0,u=0,x=1;
	ffor(i,1,len) {
		u=tr[u][S[i-1]-'a'];
		int tmp=sum[u];
		if((x<<1)&tmp) ans=i,x=((x<<1)|1)&((1<<21)-1);
		else x=((x<<1))&((1<<21)-1);
	}
	return ans;
}
int main() {
	scanf("%d %d",&n,&m);
	ffor(i,1,n) {string S;cin>>S,insert(S);}
	build();
	ffor(i,1,m) {cout<<solve()<<'\n';}
	return 0;
}
```
