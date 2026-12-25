首先询问一看就没啥性质，应该就是要一个一个去询问。

然后如果正着去做，每次计算答案，相对于上一次是不方便计算的，因为这个涉及到了一步撤销，导致后面的操作变得混乱。所以可以考虑倒着去求答案。

并且我们还可以发现一个性质，我们能改变 $x$ 的操作只有 $b$ 个，因为每次都会增加至少一个 bit。

所以如果能动态维护出来，或者快速求出对于每一个位置，当前值为 $x$ 下一步会走到哪里就可以计算了。

如果要动态维护，考虑一个暴力一点的东西，维护一个数组 $f$，$f_S$ 表示 $S$ 的子集元素中，出现最靠前的一个，于是 $x$ 的下一步就是 $f_{U\text{xor } x}$，但是显然直接维护是 $O(n 2^b)$ 的，过不去，包括空间也都爆炸了。

于是可以考虑一下定期重构，类似于分块，在序列上放置 $\frac{n}{B}$ 个关键点，对于这些关键点维护出他的 $f$ 数组，对于每一个 $f$ 都可以使用 FMT 快速计算。

于是一次跳跃的复杂度变成了 $O(B)$，也就是在块内暴力往后走，到了关键点就快速跳。对于单次询问的复杂度是 $O(Bb)$，还是不能接受。

然后你还可以注意到，除了第一次跳跃需要暴力往后走以外，其他的位置都可以直接继承任何一个之前走过的 $f$ 来快速跳跃，因为这次跳跃不会比当前位置更小，所以一定恰好是下一个合法的位置，于是单次跳跃的复杂度变成了 $O(B+b)$。

总复杂度是 $O(\dfrac{n}{B} 2^b b+nb(B+b))$，取 $B=2^{\frac{b}{2}}=1024$ 可以轻松通过。

注意一下序列中的 $0$，这样的数字必须经过，如果不处理复杂度是错的，我因为这个调了一会。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int B=1024;
int n,m;
int a[100005],ans[100005];
int lf[100005],tot,pre[100005];
int jump[100005/B+1][1<<20];
int f[1<<20];
ll sum[100005];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=n;i;i--){
		sum[i]=sum[i+1];
		if(a[i]==0) a[i]=(1<<m)-1,sum[i]+=i*m;
	}
	for(int i=n;i;i--) if((n-i+1)%B==0) lf[i]=++tot;
	for(int i=1;i<=n;i++){
		pre[i]=pre[i-1];if(lf[i]) pre[i]=lf[i];
	}
	a[n+1]=(1<<m)-1;
	for(int i=n;i;i--){
		if(lf[i]){
			for(int S=0;S<(1<<m);S++) f[S]=n+1;
			for(int j=n;j>=i;j--) f[a[j]]=j;
			for(int len=2,k=1;len<=(1<<m);len<<=1,k<<=1){
				for(int i=0;i<(1<<m);i+=len){
					for(int j=0;j<k;j++){
						f[i+j+k]=min(f[i+j+k],f[i+j]);
					}
				}
			}
			for(int S=0;S<(1<<m);S++){
				int S_=((1<<m)-1)^S;
				jump[lf[i]][S]=f[S_];
			}
		}
		for(int j=0;j<m;j++){
			int x=1<<j;
			for(int k=i;k<=n;k++){
				if(jump[lf[k]][x]){
					k=jump[lf[k]][x];
				}
				else{
					if(jump[pre[k]][x]>=k){
						k=jump[pre[k]][x];
					}
				}
				if((x&a[k])==0) x|=a[k],ans[i]+=k;
			}
		}
	}
	for(int i=1;i<=n;i++) cout<<ans[i]+sum[i]<<' ';
}
/*
*/
```
