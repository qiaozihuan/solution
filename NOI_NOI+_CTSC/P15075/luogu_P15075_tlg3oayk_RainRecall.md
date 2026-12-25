给一个（应该是）线性的做法。

$n$ 为偶数是简单的（一定可以取到下界 $n$ 且只有一种合法排列），考虑 $n$ 奇数的情况，此时无法构造到下界，但是可以构造到 $n+1$。

接下来进行打表观察，以下是对于 $p=[1,2,\dots,n]$，所有的最近错排按照字典序排序得到的矩阵：

![](https://cdn.luogu.com.cn/upload/image_hosting/vuc25o5a.webp)

发现特别有规律，由图片容易看出左上右下的两个三角中每一列数相同，而对角线呈现 $3,3,5,5,7,7,9,9,\dots$ 和 $1,1,3,3,5,5,7,7,\dots$ 的规律数列。也就是说，对于每一列，其由一个所有数都相同的前缀、所有数都相同的后缀，以及中间的不超过两个元素组成。

这是 $p=[1,2,\dots,n]$ 的答案，考虑任意一个 $p$ 的答案怎么求，那就是把这个矩阵的列按照 $p$ 进行重排，考虑每一列的取值可以看作不超过 $4$ 个区间，且答案列的取值不超过 $2$ 个区间，可以直接进行区间取交，并据此锁定第 $k$ 小的取值范围。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int T,n,k,p[N],df1[N],df2[N],an[N],zhuan[N];
struct node{
	int l,r,v1;
}ans[5],a[5],tmp[17];
bool cmp(node a,node b){
	return a.v1<b.v1;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>k;
		for(int i=1;i<=n;++i)cin>>p[i];
		if(n%2==0){
			if(k>1){
				cout<<"-1\n";continue;
			}
			for(int i=1;i<=n;i+=2){
				zhuan[i]=i+1;zhuan[i+1]=i;
			}
			for(int i=1;i<=n;++i)cout<<zhuan[p[i]]<<" ";
			cout<<'\n';
		}
		else{
			if(k>=n){
				cout<<"-1\n";continue;
			}
			for(int i=1;i<=n;++i){
				if(i%2)df1[i]=i+1;
				else df1[i]=i-1;
			}
			for(int i=n;i>=1;--i){
				if(i%2)df2[i]=i-1;
				else df2[i]=i+1;
			}
			int t=0,t2=0;
			ans[++t]={1,n-1,0};
			for(int i=1;i<=n;++i){
				a[1]={1,n-1-p[i],df1[p[i]]};
				a[2]={n-p[i],n-p[i],((p[i]+1)/2)*2+1};
				a[3]={n-p[i]+1,n-p[i]+1,(p[i]/2)*2-1};
				a[4]={n-p[i]+2,n-1,df2[p[i]]};
//				for(int j=1;j<=4;++j){
//					cout<<"qwq "<<i<<" "<<a[j].l<<" "<<a[j].r<<" "<<a[j].v1<<'\n';
//				} 
				t2=0;
				for(int j=1;j<=4;++j){
					for(int k=1;k<=t;++k){
						int l=max(a[j].l,ans[k].l),r=min(a[j].r,ans[k].r);
						if(l<=r)tmp[++t2]={l,r,a[j].v1};
					}
				}
				sort(tmp+1,tmp+t2+1,cmp);
//				for(int j=1;j<=t2;++j){
//					cout<<"ovo "<<tmp[j].l<<" "<<tmp[j].r<<" "<<tmp[j].v1<<'\n';
//				}
				int fzj=0;
				for(int j=1;j<=t2;++j){
					int len=tmp[j].r-tmp[j].l+1;
					if(k>len)k-=len;
					else{
						for(int l=j-1;l>=1;--l){
							if(tmp[l].v1==tmp[j].v1)k+=tmp[l].r-tmp[l].l+1;
						}
						fzj=tmp[j].v1;break;
					}
				}
		//		cout<<k<<'\n';
				t=0;
				for(int j=1;j<=t2;++j){
					if(tmp[j].v1==fzj)ans[++t]=tmp[j];
				}
			}
			int zun=ans[1].l;
			for(int i=1;i<=n;++i){
				a[1]={1,n-1-p[i],df1[p[i]]};
				a[2]={n-p[i],n-p[i],((p[i]+1)/2)*2+1};
				a[3]={n-p[i]+1,n-p[i]+1,(p[i]/2)*2-1};
				a[4]={n-p[i]+2,n-1,df2[p[i]]};
				for(int j=1;j<=4;++j){
					if(a[j].l<=zun&&zun<=a[j].r)an[i]=a[j].v1;
				}
			}
			for(int i=1;i<=n;++i)cout<<an[i]<<" ";cout<<'\n'; 
		}
	}
	return 0;
}
/*
1
5 3
4 5 1 2 3

7
2 1
1 2
3 2
3 2 1
4 1
1 4 2 3
5 3
4 5 1 2 3
6 1
1 6 2 3 5 4
7 5
2 3 4 5 6 7 1
8 2
8 7 6 5 4 3 2 1
*/
```
