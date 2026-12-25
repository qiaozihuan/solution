> 有 $n$ 个木块排成一行，木块的颜色依次为 $c_1,\cdots,c_n$（$c_i\in [1,K]$）。
>
>求能否将这些木块重新排列使得所有颜色的所有木块所处位置的平均值均等于 $\frac{n+1}{2}$。
>
>$1\le T\le 100,1\le K\le n\le 2\times 10^5,\sum n\le 2\times 10^5$。

首先 $n$ 是偶数的情况是简单的，显然所有木块的数量都需要是偶数，然后构造一个回文串即可。

然后考虑 $n$ 是奇数的情况。

首先如果有只有 $1$ 个木块的颜色，那么这个木块一定要放在中间，如果这样的颜色 $>1$ 种，那么无解。

否则我们随便选一个有奇数个木块的颜色放到中间。

然后考虑剩余的偶数种出现奇数次的颜色的放置（因为剩下 $n-1$ 个位置而 $n-1$ 是偶数，所以是偶数种）。

所以我们考虑对颜色两两配对，记为颜色 $A,B$，从中心点往外扩展，每种颜色拿出 $3$ 个木块，分别在中心点左边/右边构造 $BAA$ 和 $BBA$，此时发现平均坐标正好是 $\frac{n+1}{2}$，然后每种颜色的出现次数变为偶数。

你把这种构造拓展一下，设一共有 $tot$ 对，

变成 $(\frac{n+1}{2}-i,\frac{n+1}{2}-(3tot-2i+1),\frac{n+1}{2}+(3tot-i+1))$ 和 $(\frac{n+1}{2}-(tot+2i),\frac{n+1}{2}+i,\frac{n+1}{2}+(tot+i))$。

我们发现这个构造恰好能填满 $[\frac{n+1}{2}-3tot,\frac{n+1}{2}-1]\cup [\frac{n+1}{2}+1,\frac{n+1}{2}+3tot]$。

剩下的构造回文串即可。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e6 + 10;

int n,K,tot=0,cnt1=0;
int a[MAXN],b[MAXN],c[MAXN],d[MAXN];
int cnt[MAXN];

bool cmp(int p,int q){
	return cnt[p]<cnt[q];
}

int main(){
	int Num;
	scanf("%d",&Num);
	while(Num--){
		scanf("%d%d",&n,&K),tot=cnt1=0;
		FL(i,1,K) cnt[i]=0;
		FL(i,1,n) scanf("%d",&d[i]),cnt[d[i]]++;
		FL(i,1,K)
			if(cnt[i]&1) tot++,cnt1+=(cnt[i]==1);
		if(!(n&1)){
			if(tot) puts("NO");
			else{
				puts("YES");
				FL(i,1,K)
					FL(j,1,cnt[i]/2) printf("%d ",i);
				FR(i,K,1)
					FL(j,1,cnt[i]/2) printf("%d ",i);
				puts("");
			}
		}
		else{
			if(cnt1>1) puts("NO");
			else if((tot&1)&&tot-1<=n/3){
				puts("YES");
				int id=-1;
				FL(i,1,K)
					if((cnt1&&cnt[i]==1)||(!cnt1&&(cnt[i]&1))){
						id=i;
						break;
					}
				cnt[id]--;
				tot=0;
				FL(i,1,K)
					if(cnt[i]&1) a[++tot]=i,cnt[i]-=3;
				tot/=2;
				FL(i,1,tot)
					b[i]=b[3*tot-2*i+1]=c[3*tot-i+1]=a[i];
				FL(i,1,tot)
					c[i]=c[tot+i]=b[tot+2*i]=a[i+tot];
				FL(i,1,K)
					FL(j,1,cnt[i]/2) printf("%d ",i);
				FR(i,3*tot,1) printf("%d ",b[i]);
				printf("%d ",id);
				FL(i,1,3*tot) printf("%d ",c[i]);
				FR(i,K,1)
					FL(j,1,cnt[i]/2) printf("%d ",i);
				puts("");
			}
			else puts("NO");
		}
	}
}
```
