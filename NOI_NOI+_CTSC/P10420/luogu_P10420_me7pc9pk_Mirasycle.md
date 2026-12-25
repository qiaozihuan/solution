后缀自动机模板题。

建立 SAM 之后，我们可以通过在 parent tree 上递推求出每个状态的出现次数。具体来说，增量法构建 SAM 的时候，我们会构建一些实点，也会为了 endpos 集合分裂而开一些辅助点，只有对于那些实点我们才会为其赋值为 $1$。然后最后顺着 parent tree 上的 link 递推一遍即可求出每个 endpos 等价类在字符串中的出现次数。

每个 endpos 等价类中的字符串长度连续，所以对于每个状态的字符串数目可以通过 $len(u)-len(fa_u)$ 得到。

时间复杂度 $O(n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=2e6+10;
struct edge{
	int to,Next;
}edges[maxn];
char s[maxn]; int cnt=0,tot=1;
int ch[maxn][27],len[maxn],fa[maxn]; 
ll ans[maxn],sum[maxn]; int head[maxn],last=1;
void Add(int u,int v){
	edges[++cnt]=(edge){v,head[u]};
	head[u]=cnt;
}
void add(int c){
	int p=last; int np=last=++tot;
	len[np]=len[p]+1; sum[np]=1;
	for(;p&&!ch[p][c];p=fa[p]) ch[p][c]=np;
	if(!p) fa[np]=1;
	else{
		int q=ch[p][c];
		if(len[q]==len[p]+1) fa[np]=q;
		else{
			int nq=++tot;  memcpy(ch[nq],ch[q],sizeof(ch[q]));
			fa[nq]=fa[q]; len[nq]=len[p]+1;
			fa[q]=fa[np]=nq;
			for(;p&&ch[p][c]==q;p=fa[p]) ch[p][c]=nq;
		}
	}
}
void dfs(int u){
	for(int i=head[u];i;i=edges[i].Next){
		int v=edges[i].to;
		dfs(v); sum[u]+=sum[v];
	}
	ans[sum[u]]+=len[u]-len[fa[u]];
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>(s+1); int n=strlen(s+1);
	for(int i=1;i<=n;i++) add(s[i]-'a');
	for(int i=2;i<=tot;i++) Add(fa[i],i);
	dfs(1);
	for(int i=1;i<=n;i++) cout<<ans[i]<<"\n"; 
	return 0;
}
```
