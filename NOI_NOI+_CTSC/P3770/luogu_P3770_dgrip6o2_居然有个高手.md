考虑先解决第一个问题：我们先钦定第一个空位置为 X（记 X 的位置为 $p$），并算出前缀和（记作 $sum_i$）。那么当我们交换 X 与一个空位置上的 B 时（记 B 的位置为 $q$），会分段产生以下贡献：

$ \begin {cases}  sum_i=sum_i-(sum_q) & i \in [q,n]\cup[1,p) \\ sum_i=sum_i-(sum_q+1) & i\in[p,q) \end{cases}$

容易发现，最优的位置 $q$ 必然满足 $sum_q$ 最大的同时 $q$ 最大（让第二种情况的区间尽量大，减少的值就更多）。这样就解决了第一个问题。

考虑第二个问题，容易发现他其实就是要找出第 $S+1$ 优的 $q$，可以桶排解决。（最优的 $q$ 会使得特殊值为 $0$，那么第 $S+1$ 优的就会使得特殊值为 $S$）。

第三个问题事实上就是第二个问题的对偶问题，我们可以重新讨论交换 X 与 A 产生的分段贡献为：

$ \begin {cases}  sum_i=sum_i-(sum_q) & i \in [q,n]\cup[1,p) \\ sum_i=sum_i-(sum_q-1) & i\in[p,q) \end{cases}$

此时我们定义较大的 $q$ 为让特殊值尽量大的 $q$，则我们只要寻找第 $S+1$ 小的 $q$ 即可，同样桶排解决。

贴一份代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e7+5;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return x*f;
}
int p[20000005],sum[N<<1],cnt[N<<1];
int seed, n, k, S;
int getrand() {
	seed = ((seed * 12321) ^ 9999) % 32768;
	return seed;
}
void generateData() {
	scanf( "%d%d%d", &k, &seed, &S );
	int t = 0;
	n = k * 2 + 1;
	memset(p, 0, sizeof(p));
	for( int i = 1; i <= n; ++i ) {
		p[i] = (getrand() / 128) % 2;
		t += p[i];
	}
	int i = 1;
	while( t > k ) {
		while ( p[i] == 0 ) ++i;
		p[i] = 0;
		--t;
	}
	while( t < k ) {
		while( p[i] == 1 ) ++i;
		p[i] = 1;
		++t;
	}
}
int main(){
	generateData();
	int id=0;
	for(int i = 1;i<=n;i++){
		if(!p[i]){
			id=i;
			break;
		}
	}
	for(int i = id+1;i!=id;i=i%n+1){
		if(p[i])sum[i]=sum[i-1]+1;
		else sum[i]=sum[i-1]-1;
	}
	int maxn=0,now=id;
	for(int i = id;i<=n;i++){
		if(!p[i]){
			cnt[sum[i]+k]++;
			if(sum[i]>=maxn)maxn=sum[i],now=i;
		}
	}
	printf("%d\n",now);now=S+1;
	for(int i = n;i>=0;i--){
		if(now>cnt[i])now-=cnt[i];
		else {
			maxn=i-k;
			break;
		}
	}
	for(int i = n;i>=0;i--){
		if(!p[i]&&maxn==sum[i]){
			if(!(--now)){
				now=i;
				break;
			}
		}
	}
	printf("%d\n",now);
	memset(cnt,0,sizeof cnt);assert(sum[id]==0);
	for(int i = id+1;i!=id;i=i%n+1){
		if(p[i])sum[i]=sum[i-1]-1;
		else {
			sum[i]=sum[i-1]+1;
		}
	}
	for(int i = id;i<=n;i++){
		if(!p[i]){
			cnt[k-sum[i]]++;
		}
	}
	now=S+1;
	for(int i = 0;i<=n;i++){
		if(now>cnt[i])now-=cnt[i];
		else {
			maxn=k-i;
			break;
		}
	}
	for(int i = 1;i<=n;i++){
		if(!p[i]&&maxn==sum[i]){
			if(!(--now)){
				now=i;
				break;
			}
		}
	}
	printf("%d\n",now);
	return 0;
}

```
