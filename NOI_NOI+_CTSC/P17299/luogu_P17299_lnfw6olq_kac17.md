这真的有紫吗？为啥我都可以做出来？

面对这种题目，肯定是先找一些神秘的小性质啦！显然，所有木棍的总长度是不会变化的。所以如果设总长度为 $tot$ ，那么如果最后分成了 $k$ 根长度相同的小木棍，至少得满足 $tot\equiv 0\pmod {k}$ 。同时，在经过任意次操作之后，木棍的总数量是不会增加的（ $n=1$ 的情况特判一下）。根据这个观察，那么最后 $k$ 的取值就比较少了。$tot$ 是 $10^{12}$ 级别的，但是约数个数其实并不多。我们只需要对每一个合法的 $k$ 都计算一次答案即可。

然后考虑怎么计算答案。其实直接模拟就可以了，如果前一个数没有达到标准值，那么就进行一次操作，多余的往后推。如果往前补到标准值之后，剩余部分仍然超过了标准值，那么这就是不合法的。因为再进行操作的时候，前面所有元素都已经达到标准值了，所以不能往前补，只能一直往后推，推到最后就会剩下一个大数再没办法操作了。

我不会算时间复杂度，感觉还挺高的，于是就继续加小剪枝。

首先，根据我们计算答案的过程，如果标准值小于原序列中某根小木棍长度的一半，那么肯定是不合法的。这个还是很好理解的。同时，注意到每次操作最多只会删一个数（对两头进行操作的时候才可能不变化），也就是说如果我们最后要保留 $k$ 个相等的数，至少要进行 $n-k$ 次操作，这就是一个操作下界。所以如果我们当前的最优解已经是 $ans$ 了，那些 $k$ 较小的就肯定不会成为答案，可以直接不计算了。

加上上面的优化之后也是跑的飞快，时间复杂度我也算不明白，反正不会很高，毕竟本身约数个数也远到不了 $\sqrt V$ 级别。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+6;
int T,n,a[N],tmp[N];
inline int calc(int len){
    for(int i=1;i<=n;i++)a[i]=tmp[i];
    a[n+1]=0;
	int res=0,pre=0;
	if(a[1]>len)a[2]+=a[1]-len,res++;
	else if(a[1]<len)pre=a[1];
	for(int i=2;i<=n;i++){
		if(pre==0){
			if(a[i]>len)return 1e9;
			else if(a[i]<len)pre=a[i];
		}else{
			res++;
            if(a[i]+pre<len)pre=a[i]+pre;
            else{
                a[i]-=(len-pre),a[i+1]+=a[i],pre=0;
    			if(a[i]>len)return 1e9;
            }
		}
	}
	if(pre)return 1e9;
	if(a[n+1]!=len&&a[n+1]!=0)return 1e9;
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n;int tot=0,mx=0,ans=1e9;
		for(int i=1;i<=n;i++)cin>>a[i],tot+=a[i],mx=max(mx,a[i]/2);
		for(int i=1;i<=n;i++)tmp[i]=a[i];
		if(n==1){cout<<0<<'\n';continue;}
		for(int i=n;i>=1;i--){
			if(n-i>ans)break;
			if(tot%i)continue;
			int len=tot/i;if(len<=mx)continue;
			ans=min(ans,calc(len));
		}cout<<ans<<'\n';
	}
	return 0;
}
