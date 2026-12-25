# 题目意思
给出一个 01 串，每一次操作区间赋值，对于每一次操作之后，统计有多少个区间曾经的某一个版本或者现在满足整个区间均为 1。
# 做法
发现可以将整个问题转化为对于每一个节点，求出他在某一个历史版本中最远能向右拓展的距离，求和便是答案，然后考虑对于一次操作他造成的影响是什么。
如果是区间变成 0 操作不会对每一个位置的拓展长度造成影响，但是如果是 1 操作，就考虑对于哪些位置，他的拓展长度可能发生改变，首先考虑他最远能拓展到哪里，那么一定是找到区间右边最远能拓展到的 1，在考虑能影响到哪些位置，一定是从区间左边能拓展到的最远的 1 和区间右边能拓展到最远的 1，那么只需要继续维护一个线段树完成区间取 $\max$ 的操作即可，发现是吉司机线段树，套上去就好了。

再详细解释一下如何找到区间最左或者最右拓展到最远的 1，可以维护一个 01 线段树维护每一个区间的最长 1 前缀和最长 1 后缀，然后将在区间左侧或者在区间右侧的区间放入一个数组里面，然后将他们排序，排序后从左到右看，如果这个区间是被 1 撑满了，可以跳过，否则找到它的最长前后缀，然后退出查找，因为被包含的区间数量是 $\log_2n$ 个的，所以瓶颈在于排序，时间复杂度为 $O(n\log_2n\log_2\log_2n)$。

# 代码
```cpp
//mention:this code is too hard to read
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<cmath>
#define ll long long
#define P pair<int,int>
#define endl '\n'

using namespace std;
const int N=3e5+9;
ll n,q;
ll cnt,a[N],s[N];

struct node{
	int lt,rt,siz;
	int ltlen,rtlen;	
}p[N];
inline int cmp1(node x,node y){
	return x.lt<y.lt;
}
inline int cmp2(node x,node y){
	return x.lt>y.lt;
}

struct node1{
	int lt,rt;
	int siz,ltlen,rtlen;
	int tag0,tag1;
};
struct SGT1{
	#define lson(x) x<<1
	#define rson(x) x<<1|1
	
	node1 tr[N<<2];
	char s;
	
	inline void pushup(int id){
		if(tr[rson(id)].rtlen==tr[rson(id)].siz){
			tr[id].rtlen=tr[rson(id)].rtlen+tr[lson(id)].rtlen;
		}else tr[id].rtlen=tr[rson(id)].rtlen;
		
		if(tr[lson(id)].ltlen==tr[lson(id)].siz){
			tr[id].ltlen=tr[lson(id)].ltlen+tr[rson(id)].ltlen;
		}else tr[id].ltlen=tr[lson(id)].ltlen;
	}
	inline void spread(int id,int type){
		if(type==1){
			tr[id].tag0=0;
			tr[id].tag1=1;
			tr[id].ltlen=tr[id].siz;
			tr[id].rtlen=tr[id].siz;
		}else{
			tr[id].tag1=0;
			tr[id].tag0=1;
			tr[id].ltlen=0;
			tr[id].rtlen=0;
		}
	}
	inline void pushdown(int id){
		if(tr[id].tag0){
			spread(lson(id),2);
			spread(rson(id),2);
			tr[id].tag0=0;
		}
		if(tr[id].tag1){
			spread(lson(id),1);
			spread(rson(id),1);
			tr[id].tag1=0;
		}
	}
	
	inline void build(int id,int l,int r){
		tr[id].lt=l;tr[id].rt=r;
		tr[id].siz=tr[id].rt-tr[id].lt+1;
		if(l==r){
			cin>>s;	
			a[l]=s-'0';
			if(s=='1'){
				tr[id].ltlen=1;
				tr[id].rtlen=1;
			}
			return void();
		}
		
		int mid=tr[id].lt+tr[id].rt>>1;
		build(lson(id),l,mid);
		build(rson(id),mid+1,r);
		
		pushup(id);
	}
	
	inline void change(int id,int l,int r,int type){
		if(tr[id].lt>=l && tr[id].rt<=r){
			spread(id,(type==0?2:1));
			return void();
		}
		pushdown(id);
		
		int mid=tr[id].lt+tr[id].rt>>1;
		if(l<=mid) change(lson(id),l,r,type);
		if(r>mid) change(rson(id),l,r,type);
		
		pushup(id);
	}
	
	inline int query_point(int id,int x){
		if(tr[id].lt==tr[id].rt) return tr[id].ltlen;
		pushdown(id);
		
		int mid=tr[id].lt+tr[id].rt>>1;
		if(x<=mid) return query_point(lson(id),x);
		else return query_point(rson(id),x);
	}
	
	int l,r;
	inline void getseg(int id,int x,int type){
		if(x<1 || x>n) return void();
		if(type==1) l=1,r=x;
		else l=x,r=n;
		if(tr[id].lt>r || tr[id].rt<l) return void();
		if(tr[id].lt>=l && tr[id].rt<=r){
			++cnt;
			
			p[cnt].lt=tr[id].lt;
			p[cnt].rt=tr[id].rt;
			p[cnt].siz=tr[id].siz;
			p[cnt].ltlen=tr[id].ltlen;
			p[cnt].rtlen=tr[id].rtlen;
			
			return void();
		}
		pushdown(id);
		
		int mid=tr[id].lt+tr[id].rt>>1;
		
		getseg(lson(id),x,type);
		getseg(rson(id),x,type);
	}
	
	#undef lson
	#undef rson
}seg1;

struct node2{
	int lt,rt;
	int Mn,mn,cmn;
	ll tag;
	ll sum;
};
struct SGT2{
	#define lson(x) x<<1
	#define rson(x) x<<1|1
	
	node2 tr[N<<2];
	
	inline void pushup(int id){
		tr[id].Mn=min(tr[lson(id)].Mn,tr[rson(id)].Mn);
		tr[id].sum=tr[lson(id)].sum+tr[rson(id)].sum;
		
		if(tr[lson(id)].Mn==tr[rson(id)].Mn){
			tr[id].cmn=tr[lson(id)].cmn+tr[rson(id)].cmn;
			tr[id].mn=min(tr[lson(id)].mn,tr[rson(id)].mn);
		}else if(tr[lson(id)].Mn<tr[rson(id)].Mn){
			tr[id].cmn=tr[lson(id)].cmn;
			tr[id].mn=min(tr[lson(id)].mn,tr[rson(id)].Mn);
		}else{
			tr[id].cmn=tr[rson(id)].cmn;
			tr[id].mn=min(tr[lson(id)].Mn,tr[rson(id)].mn);
		}
	}
	inline void spread(int id,ll type){
		if(tr[id].tag>=type || tr[id].Mn>=type) 
			return void();
		tr[id].tag=type;
		tr[id].sum+=1ll*(type-tr[id].Mn)*tr[id].cmn;
		tr[id].Mn=type;
		return void();
	}
	inline void pushdown(int id){
		ll tmp=min(tr[lson(id)].Mn,tr[rson(id)].Mn);
		
		if(tr[lson(id)].Mn==tmp){
			spread(lson(id),tr[id].tag);
		}
		
		if(tr[rson(id)].Mn==tmp){
			spread(rson(id),tr[id].tag);
		}
		
		tr[id].tag=0;
	}
	
	inline void build(int id,int l,int r){
		tr[id].lt=l;tr[id].rt=r;
		
		if(l==r){
			tr[id].Mn=s[l];
			tr[id].mn=INT_MAX;
			tr[id].cmn=1;
			tr[id].sum=s[l];
			
			return void();
		}
		
		int mid=tr[id].lt+tr[id].rt>>1;
		build(lson(id),l,mid);
		build(rson(id),mid+1,r);
		
		pushup(id);
	}
	
	inline void change(int id,int l,int r,ll x){
		if(tr[id].Mn>=x) return void();
		if(tr[id].lt>=l && tr[id].rt<=r && tr[id].mn>x){
			spread(id,x);
			return void();
		}
		pushdown(id);
		
		int mid=tr[id].lt+tr[id].rt>>1;
		if(l<=mid) change(lson(id),l,r,x);
		if(r>mid) change(rson(id),l,r,x);
		
		pushup(id);
	}
	
	#undef lson
	#undef rson
}seg2;

int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin>>n>>q;
	seg1.build(1,1,n);
	
	for(int i=1;i<=n;i++){
		if(a[i]==1 && !a[i-1]){
			int rt=i;
			while(a[rt+1]) rt++;
			for(int j=rt;j>=i;j--)
				s[j]=rt+1;		
		}
		s[i]=max(s[i],(ll)i);
	}
	
	ll del=n*(n+1)/2;
	
	seg2.build(1,1,n);
	cout<<seg2.tr[1].sum-del<<endl;
	
	ll l,r,opt,lt,rt;
	while(q--){
		cin>>l>>r>>opt;
		if(opt==0){
			seg1.change(1,l,r,opt);
		}else{
			cnt=0;
			lt=rt=0;
			seg1.change(1,l,r,1);
			seg1.getseg(1,l-1,1);
			sort(p+1,p+cnt+1,cmp2);
			
			for(int i=1;i<=cnt;i++){
				if(p[i].siz!=p[i].ltlen){
					lt+=p[i].rtlen;
					break;
				}
				lt+=p[i].siz;
			}
			
			cnt=0;
			seg1.getseg(1,r+1,2);
			sort(p+1,p+cnt+1,cmp1);
			for(int i=1;i<=cnt;i++){
				if(p[i].siz!=p[i].ltlen){
					rt+=p[i].ltlen;
					break;
				}
				rt+=p[i].siz;
			}
			
			seg2.change(1,l-lt,r+rt,r+rt+1);
		}
		cout<<seg2.tr[1].sum-del<<endl;
	}
	
	return 0;
}
```

# 后记

代码实现偏向于简单，因为相对于大部分模板题来说都不算很难的。

但是代码较长而且出错了容易挂，所以建议仔细一点。
