先把每个添加操作和前一个添加操作建边，然后重链剖分。

我们需要实现一个 ```dfs2(a,b,now)```，它的操作是用 $f[a][1\thicksim V]$ 更新 $f[b][1\thicksim V]$，其中 $f[b][V]$ 就是增加了 $now$ 这个物品的答案。然后先遍历每个轻儿子 $I$，```dfs2(a,a+1,I)```。对于重儿子 $son$，则 ```dfs2(a,a,son)```。

最坏情况下的时间复杂度 $O(Vq)$，和空间复杂度 $O(V\log q)$。

# Code
```
#include<bits/stdc++.h>
using namespace std;
const int N=2e4+5;
int from[N],to[N<<1],I[N<<1],L666;
void Add(int x,int y){to[++L666]=from[x];I[L666]=y;from[x]=L666;}
int q,V,id[N],x[N],y[N],sz[N],son[N],out[N],f[15][N];
stack<int> s;char ch[5];bool F[N];
void dfs1(int now){
	sz[now]=1;F[now]=1;
	for(int i=from[now];i;i=to[i])
		dfs1(I[i]),sz[now]+=sz[I[i]],
		son[now]=sz[I[i]]>sz[son[now]]?I[i]:son[now];
}
void dfs2(int a,int b,int now){
	if(a^b) for(int i=1;i<=V;i++) f[a][i]=f[b][i];
	for(int i=x[now];i<=V;i++) f[a][i]=max(f[a][i],f[a][i-x[now]]+y[now]);
	out[now]=f[a][V];
	for(int i=from[now];i;i=to[i])
		if(I[i]^son[now]) dfs2(a+1,a,I[i]);
	if(son[now]) dfs2(a,a,son[now]);
}
int main(){
	scanf("%d%d",&q,&V);
	for(int i=1;i<=q;i++){
		scanf(" %s",ch);
		if(ch[0]=='a'){
			scanf("%d%d",&x[i],&y[i]);
			if(s.size()) Add(s.top(),i);
			s.push(i);
		}else F[i]=1,s.pop();
		if(s.size()) id[i]=s.top();
	}
	for(int i=1;i<=q;i++) if(!F[i]) dfs1(i),dfs2(1,0,i);
	for(int i=1;i<=q;i++) printf("%d\n",out[id[i]]);
    return 0;
}
```
