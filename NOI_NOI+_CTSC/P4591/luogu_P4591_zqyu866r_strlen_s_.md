考虑要求顺次拼接后在原串中的出现次数，于是想到 SAM。

那么求解这个每次选一个出来拼接就可以想到 dp。那么我们考虑一个这样的状态：设 $dp_{i,j}$ 表示匹配到了第 $i$ 个集合，走到了 SAM 上的第 $j$ 个节点的方案数。每次转移时就枚举上一个串走到了节点 $j$，让后暴力跳字符边，若走不动了则不合法。倘若走到了 $k$，那么就令 $dp_{i,k}=dp_{i,k}+dp_{i-1,j}$。

最后统计答案时就是求：

$$
\sum |endpos|_i \times dp_{k,i}
$$

代码如下：

```
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+10,mod=1e9+7;
struct tree {
	int ch[26],len,fa;
} t[N<<1];
int lst=1,top=1;
int siz[N<<1];
int clone(int k){t[++top]=t[k];return top;}
void insert(int x){
	int cur=++top,p=lst;lst=cur;
	t[cur].len=t[p].len+1;siz[cur]=1;
	while(!t[p].ch[x]&&p)t[p].ch[x]=cur,p=t[p].fa;
	if(!p){t[cur].fa=1;return;}
	int q=t[p].ch[x];
	if(t[q].len==t[p].len+1){t[cur].fa=q;return;}
	int c=clone(q);t[c].len=t[p].len+1;t[q].fa=t[cur].fa=c;
	while(t[p].ch[x]==q&&p)t[p].ch[x]=c,p=t[p].fa;
}
int h[N<<1],nex[N<<1],to[N<<1],tot;
void add(int x,int y) {to[++tot]=y,nex[tot]=h[x],h[x]=tot;}
void dfs(int u){
  for(int i=h[u];i;i=nex[i]){
    int v=to[i];
    dfs(v);siz[u]+=siz[v];
  }
}
void calc() {
	for(int i=2;i<=top;i++)add(t[i].fa,i);
	dfs(1);
}
int n,m,k,ans;
char c[N],a[17];
int dp[2][N<<1];
void work(int nw,int pre){
  m=strlen(a+1);
  for(int i=1;i<=top;i++){
    if(!dp[pre][i])continue;
    int p=i;
    bool fl=1;
    for(int j=1;j<=m;j++){
      int x=a[j]-'A';
      if(!t[p].ch[x]){fl=0;break;}
      p=t[p].ch[x];
    }
    if(!fl)continue;
    dp[nw][p]=(dp[nw][p]+dp[pre][i])%mod;
  }
}
signed main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>k>>(c+1);
  n=strlen(c+1);
  for(int i=1;i<=n;i++)insert(c[i]-'A');
  calc();
  dp[0][1]=1;
  int nw=0,pre=1;
  for(int i=1;i<=k;i++){
    swap(nw,pre);
    memset(dp[nw],0,sizeof(dp[nw]));
    int x;
    cin>>x;
    while(x--){
      cin>>(a+1);
      work(nw,pre);
    }
  }
  for(int i=1;i<=top;i++)ans+=1ll*dp[nw][i]*siz[i]%mod,ans%=mod;
  cout<<ans;
  return 0;
}
```
