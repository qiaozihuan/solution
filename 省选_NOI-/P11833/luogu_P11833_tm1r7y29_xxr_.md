### 前言：
大佬们怎么都写线段树，蒟蒻发一篇分块的题解。
### 思路：
首先我们将所有的箱子按照 $t_i$ 排序，从小到大分别去移动，可以证明这样是不劣的。
- 就是说假如我们先选了时间大的移动，然后选时间小的移动，如果可行，那么先移动小的再移动大的也一定可行。

然后我们看看一次移动会影响到那些其他的箱子的移动，显然加入这个箱子 $i$ 向左移动，那么他会把在 $[b_i,a_i]$ 的所有箱子都向左移动，但是这样也可能会把 $a_x<b_i$ 的箱子向左移动，但是最后他们肯定是排在一起的，且 $A_i$ 的值是公差是一的等差数列，所以我们就可以打出暴力：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define pre(i,l,r) for(int i=(l);i>=(r);--i)
const int N=2e5+5;
int L[N],R[N],bel[N],sum[N],add[N],len[N];
int A[N],B[N],C[N],n;
struct node{
	int a,b,c,id;
}p[N];
int calc(int l,int r){
	return ((l+r)*(r-l+1))/2;
}

void solve(){
	cin>>n;
	rep(i,1,n){
		cin>>p[i].a>>p[i].b>>p[i].c;p[i].id=i;
		A[i]=p[i].a;B[i]=p[i].b;C[i]=p[i].c;
	}
	sort(p+1,p+n+1,[&](const node&x,const node&y){
		return x.c<y.c;
	});
	int now=0;
	bool f=1;
	rep(i,1,n){
		int j=p[i].id;
		if(A[j]==B[j]){
			if(now>C[j]){
				f=0;
				break;
			}
			continue;
		} 
		if(A[j]>B[j]){
			int k=0;
			pre(q,j,1){
				if(A[q]<=p[i].b-(j-q)){
					break;
				}
				k=q;
			}
			rep(q,k,j) now+=A[q];
			now-=calc(p[i].b-(j-k),p[i].b);
			rep(q,k,j) A[q]=p[i].b-(j-q);
			if(now>p[i].c){
				f=0;break;
			}
		}
		if(A[j]<B[j]){
			int k=0;
			rep(q,j,n){
				if(A[q]>=p[i].b+(q-j)) break;
				k=q;
			}
			rep(q,j,k) now-=A[q];
			now+=calc(p[i].b,p[i].b+(k-j));
			rep(q,j,k) A[q]=p[i].b+(q-j);
			if(now>p[i].c){
				f=0;
				break; 
			}
		}
	}
	if(f){
		cout<<"Yes\n";
	}else{
		cout<<"No\n";
	}
}
int32_t main(){
	freopen("move.in","r",stdin);
	freopen("move.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	int c,t;
	cin>>c>>t;
	while(t--) ::solve();
	return 0;
}
//tomxi
```
然后这份代码最坏是 $O(n^2)$ 的，我们发现等差数列可以使用分块进行优化，具体来说，就是定义一个 `lz` 数组，然后记录第 $x$ 个块是否有等差数列的标记，如果有，那么这个块首元素就是这个标记的值，这样就能推出一段区间的和。这样做显然时间复杂度是 $O(T\times n\sqrt n)$ 的。

赛时代码大概长这样：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define pre(i,l,r) for(int i=(l);i>=(r);--i)
const int N=2e5+5;
int L[N],R[N],bel[N],sum[N],add[N],len[N];
int A[N],B[N],C[N],n;
struct node{
	int a,b,c,id;
}p[N];
int calc(int l,int r){
	return ((l+r)*(r-l+1))/2;
}
int get_sum(int l,int r){
	if(l>r) swap(l,r);
	int ans=0,lk=bel[l],rk=bel[r];
	if(lk^rk){
		if(add[lk]){
			ans+=calc(add[lk]+l-L[lk],add[lk]+R[lk]-L[lk]);
		}
		if(!add[lk]){
			rep(i,l,R[lk]) ans+=A[i];
		}
		if(add[rk]){
			ans+=calc(add[rk],add[rk]+r-L[rk]);
		}
		if(!add[rk]){
			rep(i,L[rk],r) ans+=A[i];
		}
		rep(i,lk+1,rk-1){
			if(add[i]){
				ans+=calc(add[i],add[i]+len[i]-1);
			}else{
				ans+=sum[i];
			}
		}
		return ans;
	}else{
		if(add[lk]){
			return calc(add[lk]+l-L[lk],add[lk]+r-L[lk]);
		}else{
			rep(i,l,r) ans+=A[i];
			return ans;
		}
	}
}
void upd(int l,int r,int k){
	if(l>r) swap(l,r);
	int lk=bel[l],now=k,rk=bel[r];
	if(lk^rk){
		sum[lk]=sum[rk]=0;
		if(add[lk]) rep(i,L[lk],R[lk]) A[i]=add[lk]+i-L[lk];
		if(add[rk]) rep(i,L[rk],R[rk]) A[i]=add[rk]+i-L[rk];
		add[lk]=add[rk]=0;
		rep(i,l,R[lk]){
			A[i]=now;++now;
		}
		rep(i,L[lk],R[lk]) sum[lk]+=A[i];
		rep(i,lk+1,rk-1){
			add[i]=now;
			sum[i]=calc(now,now+len[i]-1);
			now+=len[i]; 
		}
		rep(i,L[rk],r){
			A[i]=now;++now;
		}
		sum[rk]=0;
		rep(i,L[rk],R[rk]) sum[rk]+=A[i];
		return;
	}else{
		sum[lk]=0;
		if(add[lk])
			rep(i,L[lk],R[lk]) A[i]=add[lk]+i-L[lk];
		rep(i,l,r) A[i]=now,++now;
		add[lk]=0;
		rep(i,L[lk],R[lk]) sum[lk]+=A[i];
		return; 
	}
}
int K=0;
void init(){
	K=sqrt(n);
	rep(i,1,n) sum[i]=add[i]=0;
	rep(i,1,n) bel[i]=(i-1)/K+1;
	rep(i,1,n) R[bel[i]]=i;
	pre(i,n,1) L[bel[i]]=i;
	rep(i,1,n) sum[bel[i]]+=A[i],len[bel[i]]=R[bel[i]]-L[bel[i]]+1;
}
void solve(){
	cin>>n;
	rep(i,1,n){
		cin>>p[i].a>>p[i].b>>p[i].c;p[i].id=i;
		A[i]=p[i].a;B[i]=p[i].b;C[i]=p[i].c;
	}
	init();
	sort(p+1,p+n+1,[&](const node&xx,const node&yy){
		return xx.c<yy.c;
	});
	int now=0;
	bool f=1;
	rep(i,1,n){
		int j=p[i].id;
		int vl=get_sum(j,j);
//		cout<<vl<<endl;
		if(vl==B[j]){
			if(now>p[i].c){
				f=0;
				break;
			}
			continue;
		} 
		if(vl>B[j]){
			int l=1,r=j,pos=0,ans=j;
			while(l<=r){
				int mid=(l+r)>>1;
				int val=get_sum(mid,mid);
				if(val>p[i].b-(j-mid)){
					r=mid-1;ans=mid;pos=j-mid;
				}else{
					l=mid+1;
				}
			}
			now=now+get_sum(ans,j)-calc(p[i].b-pos,p[i].b);
			upd(ans,j,p[i].b-pos);
			if(now>p[i].c){
				f=0;
				break;
			}
		}
		if(vl<B[j]){
			int l=j,r=n,ans=j,pos=0;
			while(l<=r){
				int mid=(l+r)>>1;
				int val=get_sum(mid,mid);
				if(val<p[i].b+(mid-j)){
					l=mid+1;ans=mid;pos=mid-j;
				}else{
					r=mid-1;
				}
			}
			now=now+calc(p[i].b,p[i].b+pos)-get_sum(j,ans); 
			upd(j,ans,p[i].b);
			if(now>p[i].c){
				f=0;
				break; 
			}
		}
	}
	if(f){
		cout<<"Yes\n";
	}else{
		cout<<"No\n";
	}
}
int32_t main(){
	// freopen("move.in","r",stdin);
	// freopen("move.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	int cc,tt;
	cin>>cc>>tt;
	while(tt--) ::solve();
	return 0;
}
//tomxi
```
