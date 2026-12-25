这个题目还是比较好懂的，首先暴力比较简单，代码如下，可以得到 $58$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,q[500000],r,p,ans;
int main(){
	cin>>n>>m;
	for(long long j=0;j<n;j++){
		cin>>q[j];
	}
	for(long long k=0;k<m;k++){
		cin>>r;
		p=r;ans=0;
		for(long long j=0;j<n;j++){
			ans+=max(0LL,p-q[j]);p=max(p,q[j])+r;
		}
		cout<<ans<<'\n';
	}
}
```

然后考虑优化，假设预计答案为 $p$，也就是不用等顾客时候花费的时间，这个非常简单，是 $nd_i \times \sum_{i=1}^n t_i$。

然后我们需要找出哪些时候需要等顾客，对于第 $i$ 个顾客的烧饼做好的时间应该只和上个需要等待的用户做好的时间以及 $d_i$ 有关，所以我们设 $s_i$ 表示需要等第 $i$ 个顾客最大的 $d$，满足单调性，然后先进行二分这个 $s_i$，然后对于二分的值 $m$，通过线段树二分找出离他最近的 $s_i \ge m$ 的顾客，然后就能算出 $d=m$ 时候第 $i$ 个顾客的烧饼什么时间做完，因此就能得出 $s_i$，预处理复杂度 $O(n \log^2 n)$。

然后进行正式处理，我们采用离线做法对 $d_i$ 从大到小排序这样存在单调性，也就是新增需要处理的 $s_i$ 会只增不减，这样每次都可以只需要处理新增的 $s_i$ 即可，均摊复杂度 $O(n \log n)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
long long va[500000],bs[500000],tr[2000000],n,m,l,r,l2,r2,x[500000],y[500000],ma,lf,ans1,ans2,all,bs2,bs3,ok;set<pair<long long,long long> > db;set<long long> ac;vector<long long> ch;map<long long,long long> dr;
void ad(long long a,long long l,long long r,long long d,long long i){
	if(r<d || l>d){
		return ;
	}
	if(l==d && r==d){
		tr[a]=max(tr[a],i);
	}else{
		ad(2*a,l,(l+r)/2,d,i);ad(2*a+1,(l+r)/2+1,r,d,i);
		tr[a]=max(tr[2*a],tr[2*a+1]);
	}
}
void su(long long a,long long l,long long r,long long r2,long long d){
	if(l==r){
		lf=l;return ;
	}
	if(tr[2*a+1]>=d && (l+r)/2+1<=r2){
		su(2*a+1,(l+r)/2+1,r,r2,d);
	}else{
		su(2*a,l,(l+r)/2,r2,d);
	}
}
int main(){
	cin>>n>>m;
	for(long long j=0;j<n;j++){
		cin>>va[j];all+=va[j];
	}
	for(long long j=0;j<n;j++){
		if(ma<va[j]/(j+1)){
			bs[j]=va[j]/(j+1);
		}else{
			l=0,r=va[j]/(j+1);
			while(l<r){
				lf=0;su(1,0,n-1,j-1,(l+r+1)/2);
				if(va[lf]+(l+r+1)/2*(j-lf)<=va[j]){
					l=(l+r+1)/2;
				}else{
					r=(l+r+1)/2-1;
				}
			}
			bs[j]=l;
		}
		ad(1,0,n-1,j,bs[j]);ma=max(ma,bs[j]);db.insert(make_pair(bs[j],j));
	}
	for(long long j=0;j<m;j++){
		cin>>x[j];y[j]=x[j];
	}
	sort(x,x+m,greater<long long>());ac.insert(-1);ac.insert(2147483647);
	for(long long j=0;j<m;j++){
		if(ma<x[j]){
			dr[x[j]]=n*(n+1)/2*x[j]-all;
		}else{
			if(j!=0){
				ans2=ans2/x[j-1]*x[j];
			}
			ch.clear();
			while(db.size() && (*(--db.end())).first>=x[j]){
				ch.push_back((*(--db.end())).second);db.erase((--db.end()));
			}
			for(long long k=0;k<ch.size();k++){
				bs3=*(--ac.lower_bound(ch[k]));ans1+=(n-ch[k])*(va[ch[k]]-(bs3==-1?0:va[bs3]));ans2-=(n-ch[k])*(ch[k]-bs3)*x[j];
				bs2=*(ac.upper_bound(ch[k]));
				if(bs2!=2147483647){
					ans1+=(n-bs2)*(va[bs2]-va[ch[k]]);ans2-=(n-bs2)*(bs2-ch[k])*x[j];
					ans1-=(n-bs2)*(va[bs2]-(bs3==-1?0:va[bs3]));ans2+=(n-bs2)*(bs2-bs3)*x[j];
				}
				ac.insert(ch[k]);
			}
			dr[x[j]]=ans1+ans2+n*(n+1)/2*x[j]-all;
		}
	}
	for(long long j=0;j<m;j++){
		cout<<dr[y[j]]<<'\n';
	}
}
```
