不会做啊。

有个 $\gcd$，考虑莫反？

$$\sum_{i=1}^n\sum_{j=1}^n \sum_{d|a_i \land d|a_j}  \sum_{k|d} k\mu(\dfrac{d}{k})$$

容易发现这步是多余的，直接用欧拉函数取代为：

$$\sum_{i=1}^n\sum_{j=1}^n \sum_{d|a_i \land d|a_j}  \varphi(d)$$

提取 $d$。

$$\sum_{d=1}^{\max a_i} \varphi(d) \sum_{i=1}^n \sum_{j=1}^n [d|a_i \land d|a_j]$$

后面那一坨，认作是去找 $a$ 中两个数是且都是 $d$ 的倍数，也就是：

$$\begin{pmatrix} cnt_d \\ 2 \end{pmatrix}
$$

容易发现 $cnt_d$ 是好维护的，对于答案的贡献也是容易转移的。

考虑用莫队维护这个进程，预处理出每个 $a_i$ 的因数和欧拉函数，增删时直接扫一遍更新答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q;
int a[100005];
vector<int>z[100005];

int pri[1000005];
int tot;
int vis[1000005];
int phi[1000005];
struct node{
	int l,r,id;
}ask[100005];
int be[100005];
int len;

inline bool cmp(node x,node y){
	if (be[x.l]!=be[y.l]){
		return be[x.l]<be[y.l];
	}
	return x.r<y.r;
}

int ans[1000005];
int res;
int cnt[1000005];
inline void add(int p){
	for (int i=0;i<z[a[p]].size();i++){
		cnt[z[a[p]][i]]++;
		res+=(cnt[z[a[p]][i]]*2-1)*phi[z[a[p]][i]];
	}
	return;
}
inline void del(int p){
	for (int i=0;i<z[a[p]].size();i++){
		res-=(cnt[z[a[p]][i]]*2-1)*phi[z[a[p]][i]];
		cnt[z[a[p]][i]]--;
	}
	return;
}


signed main(){
	phi[1]=1;
	for (int i=2;i<=100000;i++){
		if (!vis[i]){
			pri[++tot]=i;
			phi[i]=i-1;
		}
		for (int j=1;j<=tot && pri[j]*i<=100000;j++){
			vis[pri[j]*i]=1;
			if (i%pri[j]==0){
				phi[i*pri[j]]=pri[j]*phi[i];
				break;
			}
			else{
				phi[i*pri[j]]=phi[i]*phi[pri[j]];
			}
		}
	}	
	for (int j=1;j<=100000;j++){
		for (int i=j;i<=100000;i+=j){
			z[i].push_back(j);
		}
	}
	cin>>n>>q;
	len=sqrt(n); 
	for (int i=1;i<=n;i++){
		be[i]=(i+len-1)/len;
		cin>>a[i];
	} 
	for (int i=1;i<=q;i++){
		cin>>ask[i].l>>ask[i].r;
		ask[i].id=i;
	}
	sort(ask+1,ask+q+1,cmp);
	int L=1,R=0;
	for (int i=1;i<=q;i++){
		while (R<ask[i].r){
			R++;
			add(R);
		}
		while (ask[i].l<L){
			L--;
			add(L);
		}
		while (ask[i].r<R){
			del(R);
			R--; 
		}
		while (L<ask[i].l){
			del(L);
			L++;
		}
		ans[ask[i].id]=res;
	}
	for (int i=1;i<=q;i++){
		cout<<ans[i]<<"\n";
	}
	return 0;
}
```
