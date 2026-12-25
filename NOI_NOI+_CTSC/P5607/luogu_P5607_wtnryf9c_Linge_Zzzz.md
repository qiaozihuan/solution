# Sol

首先把 $|S\cup T|$ 换成 $|S|+|T|-|S\cap T|$。

肯定对一个集合被插入的次数根号分治，吗？如果这么想就错完了。要对元素被插入的次数根号分治，设阈值为 $B$。

对于出现大于 $B$ 次的最多有 $\frac{m}{B}$ 个，对于这部分，每个集合维护一个长度为 $\frac{m}{B}$ 的 bitset，查询 $O(\frac{m}{Bw})$，修改 $O(1)$。

出现次数小于 $B$ 的，直接维护所有集合对之间的答案。空间会爆吗？不会。值非零的地方最多 $mB$ 个，用哈希表存即可。修改直接暴力遍历这个元素出现的所有集合然后修改答案。查询 $O(1)$，修改 $O(B)$。平衡得到总复杂度 $O(m\sqrt\frac{m}{w})$。可以通过。

卡常卡了很久，主要是换成了手写哈希表和分讨集合内元素个数来把 bitset 个数除以 $2$。

# Code

```cpp
#include <iostream>
#include <vector>
#include <bitset>
using namespace std;
typedef pair<int,int> pii;
#define fi first
#define se second
#define pb push_back
#define mp make_pair
const int N=1e6+10,nB=230,B=nB+1,T=N/nB+2;
int m,op[N],x[N],y[N],cnt[N],siz[N],id[N],num,qcnt[N],bsiz[N],pre[N],bid[N],bcnt;
bitset<T> bs[N/2+2];
int qand(int x,int y){
	if(!bid[x]&&!bid[y]){
		int tmp=(pre[x]==pre[y]);
		return min(min(bsiz[x],bsiz[y]),tmp);
	}else{
		if(!bid[x]&&bid[y])swap(x,y);
		if(bid[x]&&!bid[y])return min(bsiz[y],(int)bs[bid[x]][id[pre[y]]]);
		return (bs[bid[x]]&bs[bid[y]]).count();
	}
}
vector<int> pos[N];
int k[N],v[N],nxt[N];
int ec=1;
void add(int &hd,int p){
	k[ec]=p;
	nxt[ec]=hd;
	hd=ec++;
}
int pool[N],p;
struct HashTable{
	int N,st;
	inline void insert(int x){
		int k=x%N;
		add(pool[st+k],x);
	}
	inline int &operator[](int x){
		int p=x%N;
		for(int i=pool[st+p];i;i=nxt[i]){
			if(k[i]==x)return v[i];
		}
	}
	inline bool exist(int x){
		int p=x%N;
		for(int i=pool[st+p];i;i=nxt[i]){
			if(k[i]==x)return 1;
		}
		return 0;
	}
}h[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>m;
	for(int i=1;i<=m;i++){
		cin>>op[i]>>x[i]>>y[i];
		if(op[i]==1)cnt[y[i]]++;
		else{
			if(x[i]>y[i])swap(x[i],y[i]);
			qcnt[x[i]]++;
		}
	}
	for(int i=1;i<=m;i++){
		if(cnt[i]>nB)id[i]=++num;
		pos[i].reserve(cnt[i]);
		h[i].N=qcnt[i];
		h[i].st=p;
		p+=qcnt[i];
	}
	for(int i=1;i<=m;i++)
		if(op[i]==2)
			h[x[i]].insert(y[i]);
	for(int i=1;i<=m;i++){
		if(op[i]==1){
			siz[x[i]]++;
			if(cnt[y[i]]<=nB){
				for(int p:pos[y[i]]){
					int l=min(x[i],p),r=max(x[i],p);
					if(h[l].N&&h[l].exist(r))h[l][r]++;
				}
				pos[y[i]].push_back(x[i]);
			}else{
				bsiz[x[i]]++;
				if(bsiz[x[i]]==2){
					bid[x[i]]=++bcnt;
					bs[bid[x[i]]][id[y[i]]]=1;
					bs[bid[x[i]]][id[pre[x[i]]]]=1;
				}else if(bsiz[x[i]]==1){
					pre[x[i]]=y[i];
				}else{
					bs[bid[x[i]]][id[y[i]]]=1;
				}
			}
		}else{
			if(x[i]==y[i]){
				cout<<siz[x[i]]<<'\n';
			}else{
				int ans=qand(x[i],y[i])+h[x[i]][y[i]];
				cout<<siz[x[i]]+siz[y[i]]-ans<<'\n';
			}
		}
	}
	return 0;
}
```
