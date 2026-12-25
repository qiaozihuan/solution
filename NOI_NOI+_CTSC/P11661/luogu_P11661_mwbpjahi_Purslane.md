# Solution

个人感觉这道题还是挺厉害的啊，至少有一点启发性。

显然要建出笛卡尔树，两点 $\rm LCA$ 就是最大值。

考虑从 $[l,x]$ 中选出 $i$，$[x,r]$ 中选出 $j$，使得 $v \mid b_i - b_j$。

这有点像合并两个集合，考虑启发式合并。设 $x- l \le r- x$，这样枚举 $i$，相当于查询了 $O(n \log n)$ 次“有多少 $j \in [l,r]$ 满足 $b_j \equiv v \bmod m$”。使用根号分治 + 莫队（其实不用莫队，离线前缀和即可）容易把这个问题做到 $O(n \sqrt V \log n)$。

考虑这样一个优化：显然我们有 $O(n)$ 的暴力做法。

所以暴力选择更优的即可。

复杂度实际上不是很好算（有点复杂），但是打表发现能过。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10;
int n,a[MAXN],b[MAXN],pre[MAXN],cnt[MAXN],l[MAXN],r[MAXN];
vector<int> rev[MAXN];
vector<pair<int,int>> qr[MAXN];
LL ans;
namespace SGT {
	pair<int,int> mx[MAXN<<2];
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)	
	void build(const int k,const int l,const int r) {
		if(l==r) return mx[k]={a[l],l},void();
		build(lson,l,mid),build(rson,mid+1,r);
		return mx[k]=max(mx[lson],mx[rson]),void();	
	}
	pair<int,int> query(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return mx[k];
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return max(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));	
	}
};
void build(int ll,int rr) {
	if(ll>rr) return ;
	auto pr=SGT::query(1,1,n,ll,rr);
	int rt=pr.second;
	l[rt]=ll,r[rt]=rr;
	build(ll,rt-1),build(rt+1,rr);
	return ;
}
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
int main() {
	IO>>n;
	ffor(i,1,n) IO>>a[i],rev[a[i]].push_back(i);
	ffor(i,1,n) IO>>b[i];
	SGT::build(1,1,n);
	build(1,n);
	ffor(i,1,700) if(!rev[i].empty()) {
		int flg=0,fs=n+1,ls=0;
		for(auto id:rev[i]) {
			int l1=id-l[id]+1,l2=r[id]-id+1;
			if(min(l1,l2)*600>r[id]-l[id]+1) {
				ffor(j,l[id],id) cnt[b[j]%i]++;
				ffor(j,id,r[id]) ans+=cnt[b[j]%i];
				ffor(j,l[id],id) cnt[b[j]%i]--;	
			}
			else {
				flg=1;
				fs=min(fs,l[id]),ls=max(ls,r[id]);
				if(l1<=l2) ffor(j,l[id],id) qr[r[id]].push_back({b[j]%i,1}),qr[id-1].push_back({b[j]%i,-1});
				else ffor(j,id,r[id]) qr[id].push_back({b[j]%i,1}),qr[l[id]-1].push_back({b[j]%i,-1});
			}
		}
		if(flg) {
			if(fs>=2) fs--;
			ffor(j,0,i-1) pre[j]=0;
			ffor(j,fs,ls) {
				pre[b[j]%i]++;
				for(auto pr:qr[j]) ans+=pr.second*pre[pr.first];
				qr[j].clear();
			}
		}
	}
	ffor(i,701,500000) if(!rev[i].empty()) {
		for(auto id:rev[i]) {
			int l1=id-l[id]+1,l2=r[id]-id+1;
			if(min(l1,l2)*600>r[id]-l[id]+1) {
				ffor(j,l[id],id) cnt[b[j]%i]++;
				ffor(j,id,r[id]) ans+=cnt[b[j]%i];
				ffor(j,l[id],id) cnt[b[j]%i]--;	
			}
			else {
				if(l1<=l2) ffor(j,l[id],id) qr[r[id]].push_back({b[j]%i,i}),qr[id-1].push_back({b[j]%i,-i});
				else ffor(j,id,r[id]) qr[id].push_back({b[j]%i,i}),qr[l[id]-1].push_back({b[j]%i,-i});
			}
		}
	}
	ffor(j,0,500000) pre[j]=0;
	ffor(i,1,n) {
		pre[b[i]]++;
		for(auto pr:qr[i]) {
			int s=pr.first,d=abs(pr.second),op=pr.second/d;
			while(s<=500000) ans+=op*pre[s],s+=d;
		}
	}
	cout<<ans;
	return 0;
}
```
