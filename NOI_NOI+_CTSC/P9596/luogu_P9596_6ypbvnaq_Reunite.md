## 一
---
简单找规律可得，答案即为所有的前缀比这个数大的个数的最大值，因为假设 $i$ 之前有 $j$ 个位置的值都大于 $a_i$，那么最后这 $j$ 个值都得到 $i$ 的后面，但是每次只能带一个值跨过 $i$，所以答案是这样的。形式化的说，即求：

$$\max \limits_{i=1}^{n}{(\sum \limits_{j=1}^{i-1}[a_j >a_i])}$$

到了这里可以直接上树套树了，但是不好写，我们继续想一想，发现对于 $i<j,a_i>a_j$ 的任意二元组 $(i,j)$，$i$ 一定是劣于 $j$ 的。那么我们可以只考虑每种值最后出现的位置决策就行，因为这样是完全包含最优决策可能出现的位置的（即后缀最小值序列）。

有了上面的理论，我们可以认为，对于值 $c$ 最后一次在序列中出现的位置 $i$，序列中所有大于 $c$ 的值有 $x$ 个，对答案的贡献为：$x-(n-i)=(x+i)-n$。容易发现这肯定是对的，因为一定能取遍所有最优决策，理由同上。

现在就好做了，我们给值离散化，维护一个值域线段树和一个 $set$。线段树需要维护对于值 $c$，其大于 $c$ 的个数与序列中最后出现 $c$ 的下标和的最大值。只需要简单区间 $\pm1$，单点修改和全局查 $\max$ 的操作。$set$ 动态维护值在序列中出现的下标集合。剩下的看代码吧，没有细节。

### 总结：

对于这种求极值的题，我们可以不用盯着最优决策考虑，适当放宽条件，既可以保证取极值的正确性，又可以保证代码的码量较小。有点类似于不等式放缩，总之还得有较灵活的思维吧。
 
---
## 二
---

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <set>
using namespace std;

int n,m;
int a[500005];
int b[1000005];
int opx[500005];
int opy[500005];
int mx[4000005];
int tag[4000005];
set <int> st[1000005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void pushdown(int u){
	if(!tag[u]) return ;
	mx[u<<1]+=tag[u];
	mx[u<<1|1]+=tag[u];
	tag[u<<1]+=tag[u];
	tag[u<<1|1]+=tag[u];
	tag[u]=0;
	return ;
}

void updata(int u,int l,int r,int L,int R,int x){
	if(L>R) return ;
	if(L<=l&&r<=R){
		mx[u]+=x;
		tag[u]+=x;
		return ;
	}
	pushdown(u);
	int mid=(l+r)>>1;
	if(L<=mid) updata(u<<1,l,mid,L,R,x);
	if(R>mid) updata(u<<1|1,mid+1,r,L,R,x);
	mx[u]=max(mx[u<<1],mx[u<<1|1]);
	return ;
}

int main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) in(a[i]),b[i]=a[i];
	int cnt=n;
	for(int i=1;i<=m;i++){
		in(opx[i]),in(opy[i]);
		opx[i]++;
		b[++cnt]=opy[i];
	}
	sort(b+1,b+1+cnt);
	cnt=unique(b+1,b+1+cnt)-b-1;
	for(int i=1;i<=cnt;i++) st[i].insert(0);
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+1+cnt,a[i])-b;
	for(int i=1;i<=m;i++) opy[i]=lower_bound(b+1,b+1+cnt,opy[i])-b;
	for(int i=1;i<=n;i++) updata(1,1,cnt,1,a[i]-1,1),st[a[i]].insert(i);
	set <int> :: iterator it,ti;
	for(int i=1;i<=n;i++){
		it=st[a[i]].find(i);
		it++;
		if(it==st[a[i]].end()) updata(1,1,cnt,a[i],a[i],i);
	}
	for(int i=1;i<=m;i++){
		updata(1,1,cnt,1,a[opx[i]]-1,-1);
		updata(1,1,cnt,1,opy[i]-1,1);
		it=st[a[opx[i]]].find(opx[i]);
		it++;
		if(it==st[a[opx[i]]].end()){
			it--;
			ti=it;
			ti--;
			updata(1,1,cnt,a[opx[i]],a[opx[i]],*ti-*it);
		}
		st[a[opx[i]]].erase(opx[i]);
		a[opx[i]]=opy[i];
		st[a[opx[i]]].insert(opx[i]);
		it=st[a[opx[i]]].find(opx[i]);
		it++;
		if(it==st[a[opx[i]]].end()){
			it--;
			ti=it;
			ti--;
			updata(1,1,cnt,a[opx[i]],a[opx[i]],*it-*ti);
		}
		printf("%d\n",mx[1]-n);
	} 
	
	return 0;
}

```
