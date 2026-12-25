原本想了个逆天的二分答案带花树，不会写带花树，还发现时间复杂度貌似爆了。

# 题意：

题意应该是很明白的，去自己看。

# 思路：

我们先手玩数据，在图上画一画，可以发现，所有的匹配如果都互相连起边的话，那么每两条边都是互相相交的。

这是个很优美的性质，不是吗。

让我们证明。

用反证法，假设有点对 $(A,B)$ 和 $(C,D)$ 他们不相交（设 $A<C<D<B$），则如果我们交换了他们俩，变成 $(A,D)$ 和 $(B,C)$，可以证明，这一定是合法的。

证毕。

我们考虑枚举找一条最优答案边，则可以看出，其他的最优边的节点一定会分别在这条边的两边，那我们就可以直接二分图匹配。

好了，$O(n^3)$，由于常数比较小并且评测姬太超模啦，所以本题结束。

# AC code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10; 
int a[N],bs[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,C;cin>>n>>C;
	for(int i=0;i<n;++i)cin>>a[i];
	int K=n/2;
	for(int i=0;i<n;++i){
		for(int j=i+1;j<n;++j){
			int L0=a[j]-a[i];
			int L=min(L0,C-L0);
			int bp=j+1;
			if(bp==n)bp=0;
			int g=0;
			for(int ap=i+1;ap<j;++ap){
				int x=a[ap]-a[i];
				int low=x+L-L0;
				int up=x+C-L0-L;
				while(bp!=i){
					int y;
					if(bp>j)y=a[bp]-a[j];
					else y=a[bp]+C-a[j];
					if(y<low){
						++bp;
						if(bp==n)bp=0;
					}else{
						break;
					}
				}
				if(bp==i)break;
				int y;
				if(bp>j)y=a[bp]-a[j];
				else y=a[bp]+C-a[j];
				if(y<=up){
					++g;
					++bp;
					if(bp==n)bp=0;
				}
			}
			int m=1+g;
			if(L>bs[m])bs[m]=L;
		}
	}
	for(int k=K-1;k>=1;--k){
		if(bs[k+1]>bs[k])bs[k]=bs[k+1];
	}
	for(int k=1;k<=K;++k){
		cout<<bs[k]<<" ";
	}
	return 0;
}
```
