第一次场切紫题，写篇题解纪念，由于是构造题，方法仅供参考。

首先观察样例，发现 $n=3$ 和 $n=5$ 时，都是数字“一”在中间，奇数偶数分隔在两边。可以发现这样保证了在相邻的数都含有质因子二时质因子二才会对答案产生贡献。答案显然存在下限即质因子最多的数的质因子个数，那么贪心的想，要尽可能让相邻的数相同质因子尽可能多，所以第一步是按奇偶分治。

但这不够，尽可能将这种做法推广。像样例那样将偶数分在左边，奇数分在右边，则将左边数中二的因子都除去就与右边等价，只用考虑一边，这里考虑左边。我们接着考虑三的倍数，将三的倍数放在左边，其余放在右边，中间用二隔开，此时这个“二”与第一步的“一”类似，再将左边数中三的因子都除去，继续找五、七、十一倍数依此类推即可。

但这样分治实际复杂度是 $O(n^2)$ 的，递归层数是质数个数层的。注意到当相邻数中含有较大质数时不可能贡献答案，所以可以提前剪枝了。估算一下 200 就够了，实际上保险开 1000 也能过。

另外如果找不到相当于“一”的能够隔在左右两边的数，就只能把较小的数放在边界了，例如样例中 ```2 4 1 3 5```，右侧奇数中并没有能同时像“一”一样作左右两边因子的数。

在实现中，可以对一个数维护原数和分治中除去质因子的新数，每次找到最小质因子最小的数（可以线性筛预处理）以及用于分割的“一”并分治，得到序列后计算答案即可。

代码如下：
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,a[1000005],pre[1000005],c[1000005],d[1000005],e[1000005],cnt,ans,mi[1000005],p[1000005];
bool vis[1000005];
int read(){
	int r=0;char ch=getchar();
	while(!isdigit(ch))ch=getchar();
	while(isdigit(ch))r=(r<<1)+(r<<3)+(ch&15),ch=getchar();
	return r;
}
inline void solve(int l,int r){//分治，a[i]是原数，c[i]是新数
	if(l>=r)return;
	int w=l;
	for(int i=l+1;i<=r;i++)if(mi[c[i]]<mi[c[w]]||mi[c[i]]==mi[c[w]]&&c[i]<=c[w])w=i;
    int L=l,R=r,x=mi[c[w]];
    if(x>=1000)return;//剪枝
    for(int i=l;i<=r;i++){
    	if(i==w)continue;
    	if(mi[c[i]]==x){
		  d[L]=a[i],e[L++]=pre[c[i]];//辅助数组记录
		  }else
    	d[R]=a[i],e[R--]=c[i];
	}
	d[L]=a[w],e[L]=pre[c[w]];
   	for(int i=l;i<=r;i++){
		a[i]=d[i],c[i]=e[i];
	}
	bool is=0;
	for(int i=L+1;i<=r;i++)if(c[i]==1){//找出分隔的“一”
		is=1;
		swap(a[i],a[L+1]),swap(c[i],c[L+1]);break;
	};
	if(is)solve(l,L),solve(L+2,r);else
	solve(l,L-1),solve(L+1,r);
}
int main(){
	t=read();
	mi[1]=1e9;
	for(int i=2;i<=1000000;i++){
		if(!vis[i])p[++cnt]=i,mi[i]=i;
		for(int j=1;j<=cnt&&p[j]*i<=1000000;j++){
			vis[i*p[j]]=1;
			mi[i*p[j]]=p[j];
			if(i%p[j]==0)break;
		}
	};
	for(int i=2;i<=1000000;i++){//这里计算每个数除去最小质因子后的数
		int now=mi[i],x=i;
		while(mi[x]==now)x/=now;
		pre[i]=x;
	}
	while(t--){
		n=read();
	    for(int i=1;i<=n;i++)a[i]=c[i]=i;
	    solve(1,n);
	    ans=0;
	    for(int i=1;i<n;i++){
	    	int x=a[i],y=a[i+1],cnt=0;
	    	if(x>y)swap(x,y);
	    	if(x==1){
	    		while(y!=1){
					y=pre[y];
	    			cnt++;
				}
				ans=max(ans,cnt);
				continue;
			};
			while(x>1||y>1){//双指针计算答案，可能写复杂了
				if(mi[x]>mi[y])swap(x,y);
				if(mi[x]<mi[y]){
					x=pre[x];
	    			cnt++;
				}else{
					cnt++; x=pre[x],y=pre[y];
				}
			}
			ans=max(ans,cnt);
		} 
		printf("%d\n",ans);
	    for(int i=1;i<=n;i++)printf("%d ",a[i]);
		printf("\n"); 
	}
	return 0;
} 
```
::::
