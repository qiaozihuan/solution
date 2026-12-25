大水题。

先把 $k=1$ 判掉，显然可能的 $A$ 是 $S_{[1,i]}$ 的 border，且随长度有合法性单调性，可以倍增 $nxt_i$ 数组来快速找到合法分界点，现在的问题转化为快速判定 $S$ 的一段前缀是否能在 $[1,i]$ 不交地出现 $k$ 次。

不交出现问题可以直接每次找贪心最近的一段来做，因为不交，所以总段数是调和级数的。存在经典的 SAM 上对右端点的结束位置倍增做法，但这种水题显然不需要，注意到我们找的都是 $S$ 的前缀，那直接先求出所有位置的 $lcp_i$，$len$ 从小往大维护所有长度为 $len$ 的前缀的出现位置，达到 $lcp_x+1$ 的时候把 $x$ 删去，然后就只需要查后缀即可。直接 set 就行。

回到刚才的判定，一个更简单的刻画是判断 $S$ 的一段前缀最近不交出现 $k$ 次的位置是否 $\le i$，只需要一个 vector $O(1)$ 查就行了。

时间复杂度 $O(n\log^2 n+q\log n)$，空间复杂度$O(n\ln n)$。

---

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <set>
#define ll unsigned long long
using namespace std;

int n,q;
ll hs[200005];
ll bin[200005];
char c[200005];
int dep[200005];
int nxt[200005];
int fa[20][200005];
vector <int> g[200005];
vector <int> h[200005];
set <int> st;

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline ll get(int l,int r){return hs[r]-hs[l-1]*bin[r-l+1];}

inline int ask(int k,int x){
	if((int)h[k].size()<x) return 1e9;
	return h[k][x-1];
}

int main(){
	// freopen("qwq.in","r",stdin);
	in(n);
	scanf("%s",c+1);
	bin[0]=1;
	for(int i=1;i<=n;i++) bin[i]=bin[i-1]*131,hs[i]=hs[i-1]*131+c[i];
	for(int i=1;i<=n;i++){
		if(c[i]!=c[1]) continue;
		int l=1,r=n-i+1,mid,pos=0;
		while(l<=r){
			mid=(l+r)>>1;
			if(get(i,i+mid-1)==hs[mid]) pos=mid,l=mid+1;
			else r=mid-1;
		}
		st.insert(i);
		g[pos+1].emplace_back(i);
	}
	for(int i=1;i<=n;i++){
		for(int v:g[i]) st.erase(v);
		int pos=1;
		while(1){
			auto it=st.lower_bound(pos);
			if(it==st.end()) break;
			pos=*it+i-1;
			h[i].emplace_back(pos);
			pos++;
		}
	}
	int j=0;
	dep[1]=1;
	for(int i=2;i<=n;i++){
		while(c[j+1]!=c[i]&&j) j=nxt[j];
		if(c[j+1]==c[i]) j++;
		nxt[i]=j;
		dep[i]=dep[j]+1;
		fa[0][i]=nxt[i];
	}
	nxt[1]=1;
	for(int j=1;j<=18;j++)
		for(int i=1;i<=n;i++) fa[j][i]=fa[j-1][fa[j-1][i]];
	in(q);
	while(q--){
		int k,x;
		in(k),in(x);
		if(x==1){puts("1");continue;}
		if(!dep[k]){puts("0");continue;}
		int u=k;
		for(int i=18;i>=0;i--){
			if(!fa[i][u]) continue;
			int v=fa[i][u];
			if(ask(v,x)>k) u=v;
		}
		printf("%d\n",dep[u]-1);
	}

	return 0;
}
```
