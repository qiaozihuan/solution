# 题目意思
给出一个长度为 $n$ 的序列 $a$，和若干次询问 $l,r$，对于每一次询问求 $\sum\limits_{i=l}^r{[\sum\limits_{j=l}^{j<i}{[a_j<a_i]< k}
]}$。
# 思路
不给出思考过程。\
我们直接考虑将所有询问离线下来，发现如果左端点确定了，那么每一个在这个左端点右侧的节点是否能被选中是一定确定的，具体而言，每一个位置是否能被选中不会受到右端点的影响。\
这是一个很好的性质，经过思考发现其实我们只需要找到每一个位置前面比它小的所有位置中，最靠右的第 $k-1$ 个的位置是哪里，记为 $p_i$，如果 $p_i$ 在左端点的右侧，那么必然这个节点不会被选走，否则的话这个节点一定能选走，因为我们对于每一次询问离线下来了，所以 $l$ 从大到小枚举就可以找到答案，$p_i$ 的维护则可以通过将 $a$ 排序然后依次插入线段树，接着线段树上二分即可。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<vector>
#include<cmath>
#define ll long long

using namespace std;
const int N=1e6+9;
int n,k,q,a[N],pos[N],ans[N],book[N];
struct tl{int id,pos,kd;};
vector<tl>vec[N];
pair<int,int>b[N];

struct TREE{
	#define lowbit(x) (x&(-x))
	
	int tr[N];
	
	inline void change(int x,int y){
		for(;x<n;x+=lowbit(x))
			tr[x]+=y;
	}
	
	inline int query(int x){
		int sum=0;
		for(;x;x-=lowbit(x))
			sum+=tr[x];
		return sum;
	}
}sgt;

struct point{int lt,rt,sum;};
struct SGT{
	#define lson(x) x<<1
	#define rson(x) x<<1|1
	
	point tr[N<<2];
	
	inline void build(int id,int l,int r){
		tr[id].lt=l;tr[id].rt=r;
		if(l==r) return void();
		int mid=l+r>>1;
		build(lson(id),l,mid);
		build(rson(id),mid+1,r);
	}
	
	inline void change(int id,int x){
		if(tr[id].lt==tr[id].rt){
			tr[id].sum++;
			return void();
		}
		int mid=tr[id].lt+tr[id].rt>>1;
		if(x<=mid) change(lson(id),x);
		else change(rson(id),x);
        tr[id].sum++;
	}
	
	inline int queryy(int id,int l,int r){
		if(l>r) return 0;
		if(tr[id].lt>=l && tr[id].rt<=r)
			return tr[id].sum;
		int mid=tr[id].lt+tr[id].rt>>1;
		if(r<=mid) return queryy(lson(id),l,r);
		else if(l>mid) return queryy(rson(id),l,r);
		return queryy(lson(id),l,r)+queryy(rson(id),l,r); 
	}
	inline int query(int id,int now){
		if(tr[id].lt==tr[id].rt) return tr[id].lt;
		if(tr[lson(id)].sum>=now) return query(lson(id),now);
		return query(rson(id),now-tr[lson(id)].sum);
	}
}seg;

#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
inline bool blank(const char x) {return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
template<typename Tp> inline void read(Tp &x) {x=0; register bool z=true; register char a=gc(); for(;!isdigit(a);a=gc()) if(a=='-') z=false; for(;isdigit(a);a=gc()) x=(x<<1)+(x<<3)+(a^48); x=(z?x:~x+1);}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y) {read(x),read(y...);}
template<typename Tp> inline void write(Tp x) {if(!x) return pc(48),void(); if(x<0) pc('-'),x=~x+1; register int len=0; register char tmp[64]; for(;x;x/=10) tmp[++len]=x%10+48; while(len) pc(tmp[len--]);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y) {write(x),write(y...);}


int main(){
	read(n,k,q);
	for(int i=1;i<=n;i++){
		read(a[i]);
        book[a[i]]=i;
	}
	seg.build(1,1,n);
	for(int i=1,num;i<=n;i++){
		seg.change(1,book[i]);
		num=seg.queryy(1,1,book[i]-1);
		pos[book[i]]=(num<=k-1?1:seg.query(1,num-k+1)+1);
	}
	for(int i=1,l,r;i<=q;i++){
		read(l,r);
		vec[l].push_back({i,l,1});
		vec[r+1].push_back({i,l,-1});
	}
	
	int num=0;
	for(int i=n;i>=1;i--){
		sgt.change(pos[i],1);
		for(tl j:vec[i]){
			num=sgt.query(j.pos);
			ans[j.id]=ans[j.id]+(j.kd==1?num:-num);
		}
	}
	for(int i=1;i<=n;++i)
		write(ans[i]),pc('\n');
	return 0;
}
```
