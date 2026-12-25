鸽巢原理好题。

称 Alessia 为先手，Bernardo 为后手。

考虑什么时候后手必胜。

发现将长度序列从大到小排序后，若 $\exist i\in[1,n],x_i>\lfloor{m\over i}\rfloor$，则后手必胜，否则先手必胜。

考虑构造性证明。

- 当 $\forall i\in[1,n],x_i\leq\lfloor{m\over i}\rfloor$ 时，先手必胜。

考虑先手可以使用以下策略：

随便选择一个长度为 $x_i$ 的区间且其中没有被后手选过的点给后手。

根据鸽巢原理，当后手操作 $i-1$ 次时，最长空连续段的长度最小为 $\lceil {m-(i-1)\over i}\rceil$，也就是 $\lfloor{m\over i}\rfloor$，也就表明，先手绝对可以找到一个符合条件的区间给后手。

- 当 $\exist i\in[1,n],x_i>\lfloor{m\over i}\rfloor$ 时，后手必胜。

后手的策略有些难想，我们考虑先观察一下式子：
$$
x_i>\left\lfloor{m\over i}\right\rfloor
$$
发现可以移一下项：
$$
i>\left\lfloor{m\over x_i}\right\rfloor
$$
我们可以用惊人的注意力发现，$\lfloor {m\over x_i}\rfloor$ 为 $\le m$ 的 $x_i$ 的倍数个数，而至少有 $i$ 个区间绝对含有至少一个 $x_i$ 的倍数，于是至少会有一个 $x_i$ 的倍数被选了多次。

于是后手的策略就呼之欲出了：找到一个满足条件的 $i$，然后尽量标记 $x_i$ 的倍数就行了。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int k[100010],vis[100010];
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>k[i];
	sort(k+1,k+1+n),reverse(k+1,k+1+n);
	int pq=0;
	for(int i=1;i<=n;i++) if(k[i]>(m/i)) {pq=i;break;}
	if(!pq){
		cout<<"Alessia\n";
		cout.flush();
		for(int i=1;i<=n;i++){
			int len=k[i];
			int sm=0;
			for(int j=1;j<len;j++) sm+=vis[j];
			for(int j=len;j<=m;j++){
				sm-=vis[j-len];
				sm+=vis[j];
				if(!sm){
					cout<<len<<" "<<j-len+1<<"\n";
					cout.flush();
					int x;
					cin>>x;
					vis[x]=1;
					break;
				}
			}
		}
	}else{
		cout<<"Bernardo\n";
		cout.flush();
		for(int i=1;i<=n;i++){
			int len,l;
			cin>>len>>l;
			int r=l+len-1;
			if(r/k[pq]*k[pq]>=l) cout<<r/k[pq]*k[pq]<<"\n";
			else cout<<l<<"\n";
			cout.flush();
		}
	}
	return 0;
}
```
::::
