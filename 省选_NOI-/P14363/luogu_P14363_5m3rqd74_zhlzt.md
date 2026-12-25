考场思路，但为什么就我没调出来？

首先 $s_{i,1}=s_{i,2}$ 和 $|t_{i,1}|\neq |t_{i,2}|$ 判掉。

否则我们把每对 $s$ 和每对 $t$ 两边相同的缩掉，则 $s$ 和 $t$ 中间部分相同是 $s$ 能替换 $t$ 的必要条件，容易用字符串哈希维护。

然后对于中间部分相同的，$t$ 的左右两边应分别包含 $s$ 的左右两边。

直接上左右两棵字典树，即要求 $t$ 的左右两边对应的结点分别是 $s$ 的左右两边对应的结点的后代（含），离线树状数组维护即可。

时间复杂度 $\mathcal{O}(L+(n+q)\log L)$，空间复杂度 $\mathcal{O}(n+q+L)$。

---

2025-11-06 更新：

:::warning[错因]{open}
前缀和 continue 导致的。100->55，304->259。
```cpp line-numbers
if(pl>pr) continue;
prep[i]=prep[i-1]+pl-1;
sucp[i]=sucp[i-1]+m-pr;
```
:::

:::success[[CSP-S 2025] 谐音替换 - replace.cpp]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const ull mod=233333;
const int maxn=2e5+10,maxm=5e6+10,maxk=2500010;
int tree[maxk],dfn[maxk],dpr[maxk],id;
int headp[maxk],nxtp[maxn],posp[maxn],idxp;
int headq[maxk],nxtq[maxn],posq[maxn],qryid[maxn],ans[maxn],idxq;
int sonl[maxk][26],sonr[maxk][26],idxl,idxr;
ull valp[maxn],valq[maxn],book[maxn<<1];
vector<int>vecp[maxn<<1],vecq[maxn<<1];
int prep[maxn],sucp[maxn],preq[maxn],sucq[maxn];
char pp[maxk],sp[maxk],pq[maxk],sq[maxk],str1[maxm],str2[maxm];
bool visp[maxn],visq[maxn];
inline void upd(int p,int k,int n){
	while(p<=n) tree[p]+=k,p+=(p&-p);
}
inline int qry(int p){
	int res=0;
	while(p>=1) res+=tree[p],p-=(p&-p);
	return res;
}
inline void dfsr(int u){
	dfn[u]=++id;
	for(int i=0;i<26;i++){
		if(sonr[u][i]) dfsr(sonr[u][i]);
	}
	dpr[u]=id;
}
inline void dfsl(int u){
	for(int i=headp[u];i;i=nxtp[i]){
		int v=posp[i];
		upd(dfn[v],1,idxr);
		upd(dpr[v]+1,-1,idxr);
	}
	for(int i=headq[u];i;i=nxtq[i]){
		int v=posq[i];
		ans[qryid[i]]=qry(dfn[v]);
	}
	for(int i=0;i<26;i++){
		if(sonl[u][i]) dfsl(sonl[u][i]);
	}
	for(int i=headp[u];i;i=nxtp[i]){
		int v=posp[i];
		upd(dfn[v],-1,idxr);
		upd(dpr[v]+1,1,idxr);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int n,q;cin>>n>>q;
	int tot=0;
	for(int i=1;i<=n;i++){
		cin>>(str1+1)>>(str2+1);
		int m=strlen(str1+1);
		int pl=1,pr=strlen(str2+1);
		while(pl<=pr and str1[pl]==str2[pl]) pl++;
		while(pl<=pr and str1[pr]==str2[pr]) pr--;
		if(pl>pr){
			prep[i]=prep[i-1];
			sucp[i]=sucp[i-1];
			continue;
		}
		prep[i]=prep[i-1]+pl-1;
		for(int j=1;j<pl;j++){
			pp[prep[i]-j+1]=str1[j];
		}
		sucp[i]=sucp[i-1]+m-pr;
		for(int j=m;j>pr;j--){
			sp[sucp[i]-m+j]=str1[j];
		}
		for(int j=pl;j<=pr;j++){
			valp[i]=valp[i]*mod+(int)str1[j];
			valp[i]=valp[i]*mod+(int)str2[j];
		}
		book[++tot]=valp[i];
		visp[i]=1;
	}
	for(int i=1;i<=q;i++){
		cin>>(str1+1)>>(str2+1);
		int m=strlen(str1+1);
		int pl=1,pr=strlen(str2+1);
		if(pr!=m){
			preq[i]=preq[i-1];
			sucq[i]=sucq[i-1];
			ans[i]=0;
			continue;
		}
		while(pl<=pr and str1[pl]==str2[pl]) pl++;
		while(pl<=pr and str1[pr]==str2[pr]) pr--;
		preq[i]=preq[i-1]+pl-1;
		for(int j=1;j<pl;j++){
			pq[preq[i]-j+1]=str1[j];
		}
		sucq[i]=sucq[i-1]+m-pr;
		for(int j=m;j>pr;j--){
			sq[sucq[i]-m+j]=str1[j];
		}
		for(int j=pl;j<=pr;j++){
			valq[i]=valq[i]*mod+(int)str1[j];
			valq[i]=valq[i]*mod+(int)str2[j];
		}
		book[++tot]=valq[i];
		visq[i]=1;
	}
	sort(book+1,book+1+tot);
	tot=unique(book+1,book+1+tot)-book-1;
	for(int i=1;i<=n;i++){
		if(visp[i]){
			valp[i]=lower_bound(book+1,book+1+tot,valp[i])-book;
			vecp[valp[i]].push_back(i);
		}
	}
	for(int i=1;i<=q;i++){
		if(visq[i]){
			valq[i]=lower_bound(book+1,book+1+tot,valq[i])-book;
			vecq[valq[i]].push_back(i);
		}
	}
	for(int i=1;i<=tot;i++){
		idxl=1,idxr=1,idxp=0,idxq=0,id=0;
		for(int j:vecp[i]){
			int pl=1;
			for(int k=prep[j-1]+1;k<=prep[j];k++){
				int cur=pp[k]-'a';
				if(sonl[pl][cur]) pl=sonl[pl][cur];
				else pl=sonl[pl][cur]=++idxl;
			}
			int pr=1;
			for(int k=sucp[j-1]+1;k<=sucp[j];k++){
				int cur=sp[k]-'a';
				if(sonr[pr][cur]) pr=sonr[pr][cur];
				else pr=sonr[pr][cur]=++idxr;
			}
			posp[++idxp]=pr;
			nxtp[idxp]=headp[pl];
			headp[pl]=idxp;
		}
		for(int j:vecq[i]){
			int pl=1;
			for(int k=preq[j-1]+1;k<=preq[j];k++){
				int cur=pq[k]-'a';
				if(sonl[pl][cur]) pl=sonl[pl][cur];
				else break;
			}
			int pr=1;
			
			for(int k=sucq[j-1]+1;k<=sucq[j];k++){
				int cur=sq[k]-'a';
				if(sonr[pr][cur]) pr=sonr[pr][cur];
				else break;
			}
			posq[++idxq]=pr;
			qryid[idxq]=j;
			nxtq[idxq]=headq[pl];
			headq[pl]=idxq;
		}
		dfsr(1);
		dfsl(1);
		for(int j=1;j<=idxl;j++){
			headp[j]=headq[j]=0;
			for(int k=0;k<26;k++){
				sonl[j][k]=0;
			}
		}
		for(int j=1;j<=idxr;j++){
			for(int k=0;k<26;k++){
				sonr[j][k]=0;
			}
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
:::
