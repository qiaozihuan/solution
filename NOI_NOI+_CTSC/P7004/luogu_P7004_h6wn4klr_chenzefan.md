[题目传送门](https://www.luogu.com.cn/problem/P7004)
## 思路
将军！

限制为 $100$ 次，猜测是 $\log$ 级别的，因为 $\log^2$ 超了。首先考虑二分。

为什么可以用二分？考虑到我们速度 $q$ 恒定。虽然确定 $q$ 不能得到位置，但确定位置就能得到 $q$。且我们要得到 $q$ 一定越分越小。这一点显然。故可以二分。

考虑询问 $l,r$，设此时询问的是第 $t$ 轮。不难发现可以通过前面 $t-1$ 轮询问答案得到速度的区间。具体来说，$q_{\max}=\displaystyle\max_{i\in[1,t-1]} \frac{r_t-l_i}{t-i},q_{\min}=\displaystyle\min_{i\in[1,t-1]} \frac{l_t-r_i}{t-i}$。

所以下一次询问的左右边界就是 $l_t+q_{\min},r_t+q_{\max}$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
int p,v,L[N],R[N],t;
bool check(int l,int r){
	printf("check %d %d\n",l,r);fflush(stdout);
	string s;cin>>s;
	return (s=="Yes");
}
signed main(){
	scanf("%d%d",&p,&v);
	int l=0,r=p,left_v=0,right_v=v;
	while(l<r){
		int mid=l+r>>1;
		if(check(l,mid)) r=mid;
		else l=mid+1;
		for(int i=1;i<=t;i++){
			left_v=max(left_v,(l-R[i-1])/(t-i+1));
			right_v=min(right_v,(r-L[i-1])/(t-i+1));
		}
        L[t]=l,R[t]=r;
		l+=left_v,r+=right_v,t++;
	}
	printf("answer %d",l);fflush(stdout);
	return 0;
}
```
撒花！
