#### 思路分析

提供一种使用回滚莫队的不那么需要脑子的做法。


我们发现在做莫队时右端点右移是最好处理的，只需要用 $b_i$ 来表示第 $i$ 个数现在的值是第 $b_i$ 个操作赋给它的，在右移时直接交换即可。

那么考虑左端点左移怎么做，其实也是简单的，具体地，维护一个 $cnt_i$ 表示第 $i$ 个操作对答案产生了 $cnt_i$ 倍的贡献，则在处理操作一时直接将答案减掉 $x$ 上的贡献，再把 $x$ 上加的倍数挪到现在这个操作上来就可以了，操作二同理，操作三直接加即可。

可以将原本的值视为第 $1\sim n$ 次操作给它的，而真正的操作视为第 $n+1\sim n+m$ 次操作。

套回滚莫队的板子即可。


时间复杂度 $\mathcal{O(n\sqrt{n})}$。

#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define ull unsigned int
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=4e5+10;
const int M=1e3+10; 
const int mod=4294967296;
const int inf=1e18;
struct ques{
	int l,r;
	int id;
}qu[N];
int n,m,rb,sz,q,zhi=1;
int res;
int op[N],x[N],y[N];
int ans[N];
int cnt[N],b[N];
int a[N];
int L[N],R[N],l,r;
vector<pair<int,int> >clb,clcnt;
bool cmp(ques a,ques b){
	if ((a.l-1)/sz!=(b.l-1)/sz) return (a.l-1)/sz<(b.l-1)/sz;
	return a.r<b.r; 
}
signed main(){
//	freopen("AAA.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	F(i,1,n) cin>>a[i];
	F(i,1,m){
		cin>>op[i];
		if (op[i]==1){
			cin>>x[i]>>a[i+n];
		}
		else if (op[i]==2){
			cin>>x[i]>>y[i];
		}
		else{
			cin>>x[i];
		}
	}
	cin>>q;
	sz=sqrt(m);
	F(i,1,m){
		rb=max(rb,(i-1)/sz+1);
		L[rb]=(rb-1)*sz+1;
		R[rb]=max(R[rb],i);
	}
	F(i,1,q) cin>>qu[i].l>>qu[i].r,qu[i].id=i;
//	F(i,1,rb){
//		cout<<"-----  "<<i<<' '<<L[i]<<' '<<R[i]<<'\n';
//	}
	sort(qu+1,qu+1+q,cmp);
	F(i,1,rb){
		l=R[i]+1;
		r=R[i];
		F(j,1,n+m) b[j]=cnt[j]=0;
		F(j,1,n) b[j]=j;
		res=0;
		while (zhi<=q && (qu[zhi].l-1)/sz+1==i){
			if ((qu[zhi].l-1)/sz==(qu[zhi].r-1)/sz){
				res=0;
				clb.clear();
				F(j,qu[zhi].l,qu[zhi].r){
					if (op[j]==1){
						clb.pu(mpr(x[j],b[x[j]]));
						b[x[j]]=j+n;
					}
					else if (op[j]==2){
						clb.pu(mpr(x[j],b[x[j]]));
						clb.pu(mpr(y[j],b[y[j]]));
						swap(b[x[j]],b[y[j]]); 
					}
					else{
						res+=a[b[x[j]]];
					}
				}
//				F(j,1,n) b[j]=j;
				R(j,(int)clb.size()-1,0) b[clb[j].first]=clb[j].second;
				ans[qu[zhi].id]=res%mod;
				res=0;
			}
			else{
				clcnt.clear();
				while (r<qu[zhi].r){
					r++;
					if (op[r]==1){
						b[x[r]]=r+n;
					}
					else if (op[r]==2){
						swap(b[x[r]],b[y[r]]); 
					}
					else{
						cnt[b[x[r]]]++;
						res+=a[b[x[r]]];
					}
				}
				int lst=res;
				while (l>qu[zhi].l){
					l--;
					if (op[l]==1){
						clcnt.pu({l+n,cnt[l+n]});
						clcnt.pu({x[l],cnt[x[l]]});
						res-=cnt[x[l]]*a[x[l]];
						res+=cnt[x[l]]*a[l+n];
						cnt[l+n]=cnt[x[l]];
						cnt[x[l]]=0;
					}
					else if (op[l]==2){
						clcnt.pu({x[l],cnt[x[l]]});
						clcnt.pu({y[l],cnt[y[l]]});
						res-=cnt[x[l]]*a[x[l]];
						res-=cnt[y[l]]*a[y[l]];
						res+=cnt[x[l]]*a[y[l]];
						res+=cnt[y[l]]*a[x[l]];
						swap(cnt[x[l]],cnt[y[l]]);
					}
					else{
						clcnt.pu({x[l],cnt[x[l]]});
						cnt[x[l]]++;
						res+=a[x[l]];
					}
				}
				ans[qu[zhi].id]=res%mod;
				res=lst;
				l=R[i]+1;
				R(j,(int)clcnt.size()-1,0){
					cnt[clcnt[j].first]=clcnt[j].second;
				}
			}
			zhi++;
		}
	}
	F(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
