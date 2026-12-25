# 题解：P14648 [POI 2025/2026 #1] 浏览器 / Przeglądarka internetowa
集训考到了这题。
## 思路
B 即 Backspace，E 即 Enter，T 即 Tab。

首先给要查询的所有单词建个 Trie。显然所有的操作都是在这个 Trie 里面存在的节点中进行的，加字符相当于走向儿子，B 相当于走向父亲，E 相当于回到根。

T 操作有点诈骗，最优肯定是在当前输入为空串时按，效果为跳到上一次按 E 所在的节点。

可以自底向上算每个节点 $u$ 子树内最深的目标单词深度，记为 $dp_u$。

然后按 dfs 序遍历这颗 Trie，如果遍历到了一个单词就先提交，然后按这个节点的儿子 $dp_{ch}$ 的值升序遍历，最深的子树最晚遍历，这样是最优的。

提交完一个单词所在的节点 $s$ 有两种继续走向下一个单词所在的节点 $t$ 的方法：

- 直接从根节点走向 $t$。
- 按 T 跳到 $s$，再沿 $s\to \text{LCA}(s,t) \to t$ 这条路径走。

直接取最短的一条走就行了。

## 代码
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=b;a<=c;a++)
#define Fro(a,b,c) for(int a=b;a>=c;a--)
#define int long long
#define pb push_back
using namespace std;
constexpr int N=5e5+5,MOD=998244353,M=1e6+5;
int hd[M],to[M],nx[M],fa[M],dep[M],dp[M],tot,ec;
char ch[M],ed[M];
int tid[M],tc,n,sl,a[26],c;
vector<int> ord;
string ans,pre,cur;
int ins(int u,char c){
	for(int e=hd[u];e;e=nx[e])
		if(ch[e]==c)
			return to[e];
	int v=++tot;
	fa[v]=u,dep[v]=dep[u]+1,++ec,to[ec]=v;
	ch[ec]=c,nx[ec]=hd[u],hd[u]=ec;
	return v;
}
void dfs(int u){
	for(int e=hd[u];e;e=nx[e]){
		int v=to[e];
		cur.pb(ch[e]);
		if(ed[v]){
			if(pre.empty()){
				ans.append(cur);
				ans.pb('E');
			}
			else{
				int l=0,lim=min(pre.size(),cur.size());
				while(l<lim&&pre[l]==cur[l])l++;
				int c1=cur.size()+1,c2=pre.size()+cur.size()-2ll*l+2;
				if(c2<c1){
					ans.pb('T');
					For(i,1,pre.size()-l)
						ans.pb('B');
					for(int i=l;i<cur.size();i++)
						ans.pb(cur[i]);
					ans.pb('E');
				}
				else{
					ans.append(cur);
					ans.pb('E');
				}
			}
			pre=cur;
		}
		dfs(v);
		cur.pop_back();
	}
}
signed main(){
	cin>>n;
	string s;
	For(i,1,n){
		cin>>s;
		sl+=s.size();
		int u=0;
		for(char c:s)
			u=ins(u,c);
		if(!ed[u]){
			ed[u]=1;
			tid[u]=++tc;
		}
	}
	ord.pb(0);
	for(int i=0;i<ord.size();i++){
		int u=ord[i];
		for(int e=hd[u];e;e=nx[e])
			ord.pb(to[e]);
	}
	Fro(i,ord.size()-1,0){
		int u=ord[i],mx=ed[u]?dep[u]:0;
		for(int e=hd[u];e;e=nx[e])
			mx=max(mx,dp[to[e]]);
		dp[u]=mx;
	}
	For(u,0,tot){
		c=0;
		for(int e=hd[u];e;e=nx[e])
			a[c++]=e;
		if(c>1)
			sort(a,a+c,[&](int x,int y){
				int dx=dp[to[x]],dy=dp[to[y]];
				if(dx!=dy)return dx<dy;
				return ch[x]<ch[y];
			});
		hd[u]=c?a[0]:0;
		For(i,0,c-1)
			nx[a[i]]=i+1<c?a[i+1]:0;
	}
	dfs(0);
	cout<<ans.size()<<"\n"<<ans<<"\n";
	return 0;
}
```
