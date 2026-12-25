赛时不知道为什么写成了 $O(n^2)$ 的但是没发现，超级生气暴怒。虽然改成 $O(n\sqrt{n})$ 还是卡常了很久。

默认 $n,q$ 同阶。

发现答案不超过 $\dfrac{r-l+1}k$，所以考虑根号分治。

首先 manacher 一遍求出 $b_i$ 表示以 $i$ 为中心的最长回文串长度和 $c_i$ 表示以 $(i,i+1)$ 为中心的最长回文串长度。

对于 $\le \sqrt{n}$ 的 $k$，我们首先枚举 $k$。然后注意到回文串的长度只会是 $k$ 和 $k+1$，我们可以对每个 $i$ 求出它能否后接一个 $k$ 和 $k+1$。然后不难发现每个点必然跳到离它最近的可以跳到的点。所以每个点和它的后继的连边形成了一棵以 $n+1$ 为根的根向树。然后我们要求一个最浅的满足要求的祖先。由于我们要求快速的预处理，可以考虑求出每个点的 $\sqrt{\dfrac nk}$ 级祖先，然后类似 bsgs，先跳大块再一步步跳即可。

对于 $>\sqrt{n}$ 的 $k$，我们只需要支持 $O(\sqrt{n})$ 单点修改，$O(1)$ 找到 $>x$ 的第一个合法点。这个有点难，但是只有 $q$ 个查询，所以可以考虑分块，每个点记录在它所在块内它后面的第一个合法点，每次询问最多跳 $O(\sqrt{n})$ 个块，而块内找合法点是 $O(1)$ 的，也容易 $O(\sqrt{n})$ 修改。

所以时间复杂度为 $O(n\sqrt{n})$，比较卡常，当然也可能是我写差了。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int block=450;
int n,m,stk[200005],bb,tp,ans[200005],a[400005],len[400005],b[200005],c[200005],nb[200005],nxt[200005],nr[200005];
int bl[200005],nt[200005],vis[200005],ss[200005];
string str;
vector<array<int,3>> q[200005];
bitset<200005> vis0,vis1,usd;
vector<int> g[200005],tag[200005];
void dfs(int x){
	if(tp<=bb) nb[x]=n+1;
	else nb[x]=stk[tp-bb+1];
	stk[++tp]=x;
	for(int v:g[x])
		dfs(v);
	tp--;
}
inline int qry(int l,int r,int k){
	int res=0;
	while(r-l+1>=k){
		l+=(k-1)/2;
		if(!(k&1)&&c[l]*2<k) l++;
		while(nt[l]!=l&&l<=r) l=nt[l];
		if(l>r) break;
		int len=k/2+((k&1)&&b[l]*2-1<k);
		if(l+len>r) break;
		l+=len+1,res++;
	}
	return res;
}
inline void del(int x){
	for(int p:tag[x]){
		int l=(bl[p]-1)*block+1,r=min(n,bl[p]*block);
		if(p==r) nt[r]=(c[r]*2<=x&&b[r]*2-1<=x?r+1:r),p--;
		for(int j=p;j>=l;j--)
			nt[j]=(c[j]*2<=x&&b[j]*2-1<=x?nt[j+1]:j);
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>str;
	for(int i=1,l,r,k;i<=m;i++)
		cin>>l>>r>>k,q[k].push_back({l,r,i});
	for(int i=1;i<=n;i++)
		a[i*2]=str[i-1]-'a'+1;
	for(int i=1,mx=0,r=0;i<=n*2+1;i++){
		if(mx+r<=i){
			len[i]=1;
			while(i>len[i]&&i+len[i]<=2*n+1&&a[i+len[i]]==a[i-len[i]])
				len[i]++;
		}
		else{
			len[i]=min(len[2*mx-i],mx+r-i);
			while(i>len[i]&&i+len[i]<=2*n+1&&a[i+len[i]]==a[i-len[i]])
				len[i]++;
		}
		if(mx+r<i+len[i]) mx=i,r=len[i];
	}
	for(int i=1;i<=n;i++) b[i]=len[i*2]/2,c[i]=len[i*2+1]/2,tag[b[i]*2-1].push_back(i),tag[c[i]*2].push_back(i);
	double Tim=0;
	for(int k=1;k<=n;k++){		
		if(q[k].size()<=2*k) continue;
		usd[k]=1,bb=sqrt(n/k)+1;
		vis1.reset(),vis0.reset();
		for(int i=1;i<=n;i++){
			g[i+1].clear();
			if(b[i]*2-1>=k)
				vis1[i-k/2]=1;
			if(c[i]*2>=k)
				vis0[i-(k-1)/2]=1;
		}
		int l0=(k+1)/2*2,l1=k/2*2+1;
		nr[n+1]=nb[n+1]=nxt[n+1]=n+1;
		for(int i=n-k+1,pos=n+1,lst=n+1;i;i--){
			nxt[i]=nxt[i+1];
			if(!vis0[i]&&!vis1[i]) continue;
			nxt[i]=i;
			int ln=min(vis0[i]?l0:n+5,vis1[i]?l1:n+5);
			while(pos>=i+ln){
				if(vis0[pos]||vis1[pos]) lst=pos;
				pos--;
			}
			nr[i]=lst,g[lst].push_back(i);
		}
		ss[tp=1]=n+1;
		int ln=0;
		while(tp){
			ln-=vis[tp],vis[tp]=0,vis[tp-1]++;
			int x=ss[tp];tp--;
			if(ln<=bb) nb[x]=n+1;
			else nb[x]=stk[ln-bb+1];
			stk[++ln]=x;
			for(int v:g[x])
				ss[++tp]=v;
		}
		for(auto x:q[k]){
			int l=x[0],r=x[1],id=x[2];
			l=nxt[l];
			int res=0;
			while(1){
				int i=nb[l],ln=min(vis0[i]?l0:n+5,vis1[i]?l1:n+5);
				if(i+ln-1<=r) l=i,res+=bb;
				else{
					while(1){
						ln=min(vis0[l]?l0:n+5,vis1[l]?l1:n+5);
						if(l+ln-1<=r) l=nr[l],res++;
						else break;
					}
					break;
				}
			}
			ans[id]=res;
		}
	}
	for(int i=1;i<=n;i++) bl[i]=(i-1)/block+1;
	for(int i=n;i;i--)
		nt[i]=i;
	for(int k=1;k<=n;k++){
		if(!usd[k])
			for(auto x:q[k])
				ans[x[2]]=qry(x[0],x[1],k);
		del(k);
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
    return 0;
}
/*
9 1
abaccabba
2 9 2
*/
```
