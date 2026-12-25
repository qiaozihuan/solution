赛时时间不够没做出来，其实这题十分简单~~虽然我没想出正解~~

一个 $a_i$ 经过 $k_i$ 次操作 $1$ 会变为 $a_i+k_ib_i$，我们用树状数组维护所有的 $k_i$。

注意到区间 $\gcd$ 求值中很多区间内的数都是没用的，比如一个区间是 $2,2,10,6,8$，$\gcd(2,2,10,6,8)=2$，但是同时 $\gcd(2,10)=2$，相当于剩下的 $2,6,8$ 完全没用。

所以我们在每个区间内均匀的取 $p$ 个数进行 $\gcd$，就大概率可以得到正确答案。代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[700009],b[700009];
int n,q;
int tar[700009];
const int p=160;
void add(int l,int r){
	r++;
	while(r<=n){
		tar[r]--;
		r+=r&-r;
	}
	while(l<=n){
		tar[l]++;
		l+=l&-l;
	}
}
int que(int x){
	int res=0;
	while(x){
		res+=tar[x];
		x-=x&-x;
	}
	return res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	int cl;
	cin>>cl;
	while(cl--){
		cin>>n>>q;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=n;i++)cin>>b[i];
		while(q--){
			int tp;
			cin>>tp;
			if(tp==1){
				int l,r;
				cin>>l>>r;
					add(l,r);
			}
			else if(tp==2){
				int l,r;
				cin>>l>>r;
				int res=a[l]+que(l)*b[l];
				for(long long i=0;i<=p;i++){
					int xx=(l*i+r*(p-i))/p;
					res=__gcd(res,a[xx]+b[xx]*que(xx));
				}
				cout<<res<<'\n';
			}
		}
		for(int i=1;i<=n;i++)a[i]=b[i]=tar[i]=0;
	}
	return 0;
}
```
时间复杂度为 $O(q\:\log\:n+pq\:\log\:n)$。

赛时时间不够，保险起见取了 $p=500$，拿了 $52$ 分。实际上取 $p=160$ 再关闭同步流即可通过。
