这是一种复杂度正确但不优的神秘算法，建议谨慎阅读。

对于每一个数组分开二分位置是 $O(k\log n)$ 的，显然过不去。所以我们想到把一些数组合并到一起进行二分位置。对于合并后的大数组，我们从后到前扫一遍，预处理每一个位置对应的所有原数组的前驱，这样可以在二分完后 $O(1)$ 找到大数组对应的各个答案。

但是如果我们把所有的数组都合并到一起，预处理的空间复杂度就会来到惊人的 $O(k^2n)$，完全无法承受，所以我们考虑一种折中的方案，即对数组分块后进行合并，减小空间的同时平衡预处理和查询的复杂度。

我们设块长为 $B$，则把数组共分成 $O(\frac{k}{B})$ 个块。

预处理部分：每一个块的长度为 $O(nB)$，每一个位置还需要预处理 $O(B)$ 个信息，总时间复杂度为 $O(Bn\log{(Bn)}+B^2n)$，总空间复杂度为 $O(kn+B^2n)$。

询问部分：每一个询问二分次数为 $O(\frac{k}{B})$，二分完查表的次数为 $O(k)$，总时间复杂度就是 $O(\frac{k}{B}\log{(nB)}+k)$。

合到一起：总时间复杂度为 $O(\frac{k}{B}(Bn\log{(Bn)}+B^2n)+q(\frac{k}{B}(\log{n}{B}+B)))$，总空间复杂度为 $O(kn+B^2n)$。我们认为 $\log B$ 和 $\log n$ 同阶，所以原式简化为 $O(kn\log n+kBn+\frac{qk}{B}\log n+qk)$。当 $B=\sqrt{\frac{q\log n}{n}}$ 时取到最优时间复杂度 $O(kn\log n+k\sqrt{nq\log n}+qk)$，此时空间复杂度为 $O(kn+q\log n)$。

实际性能：应当把块长调小一些，否则会 MLE，在 $B=0.5\sqrt{\frac{q\log n}{n}}$ 时可以很好地通过本题。虽然时间复杂度分析看起来很吓人，但是写起来很方便，最大点 $\texttt{511 ms}\ \texttt{56.80 MB}$。

```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 10005
#define MAXK 105
int n,k,q,d,a[MAXK][MAXN];
int sz,bs,L[MAXK],R[MAXK];
vector<pair<int,int>> b[MAXK];
vector<int> nxt[MAXK][MAXK];
int t[MAXK];
void init(){
	sz=sqrt(q*log2(n)/n)*0.5;
	if(sz==0) sz=1;
	if(sz>k) sz=k;
	bs=(k+sz-1)/sz;
	For(i,1,bs){
		L[i]=(i-1)*sz+1;
		R[i]=i*sz;
	}
	R[bs]=k;
	For(i,1,bs){//O(B/k)
		For(j,L[i],R[i]){//O(B)
			For(k,1,n){//O(n)
				b[i].push_back({a[j][k],j});
			}
		}
		For(j,L[i],R[i]){//Memery:O(B^2n)
			nxt[i][j].resize(b[i].size());
		}
		sort(b[i].begin(),b[i].end());//O(Bnlog(Bn))
		dFor(j,b[i].size()-1,0){//O(Bn)
			t[b[i][j].second]=b[i][j].first;
			For(k,L[i],R[i]){//O(B)
				nxt[i][k][j]=t[k];
			}
		}
		memset(t,0,sizeof(t));
	}
}
int query(int x){
	int ans=0;
	For(i,1,bs){//O(k/B)
		int pos=lower_bound(b[i].begin(),b[i].end(),pair<int,int>{x,-1})-b[i].begin();//O(log(nB))
		if(pos==b[i].size()) continue;
		For(j,L[i],R[i]){//O(B)
			ans^=nxt[i][j][pos];
		}
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k>>q>>d;
	For(i,1,k){
		For(j,1,n){
			cin>>a[i][j];
		}
	}
	init();
	int last=0;
	For(i,1,q){
		int x;
		cin>>x;
		x^=last;
		int ans=query(x);
		if(i%d==0){
			cout<<ans<<'\n';
		}
		last=ans;
	}
	return 0;
}
```
