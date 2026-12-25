## [P10671 BZOJ1278 向量 vector](https://www.luogu.com.cn/problem/P5955)
[P5955](https://www.luogu.com.cn/problem/P10671) 的双倍经验。

这道题的做法很简单其他题解也都是这个做法，我就不赘述了。那么这篇题解主要是证明，而用数学符号证明我不敢保证没有漏洞，而且也不一定看得懂，所以我边画图边用文字来证明。

### 做法
极角排序后从双指针地选取连续区间满足所有投影在最终向量正方向上。
### 证明 1：答案为极角排序后的一段区间。
根据向量和，选取向量的加法顺序与结果显然无关。  
![](https://cdn.luogu.com.cn/upload/image_hosting/3zi5daym.png)  
如图，假设排序后，所有区间中向量和的模长最长为 $\vec{a}$，构成它的向量分别为 $\vec{a_1},\vec{a_2},...,\vec{a_n}$。

此时我们考虑不在这个区间内的向量 $\vec{b}$，因为与顺序无关，我们将其放在最后一个向量的末端考虑。

![](https://cdn.luogu.com.cn/upload/image_hosting/t5wndpqa.png)

我们如图进行分区。  

1 区和 3 区表示投影在 $\vec{a}$ 正方向的向量方向范围，显然，如果存在 $\vec{b}$ 这两个区内，那么此时 $\vec{a}$ 不满足**所有区间中向量和的模长最长**这个条件。  
2 区表示 $\vec{a_1}$ 到 $\vec{a_n}$ 的向量方向范围，$\vec{b}$ 也不会出现。  
4 区则表示投影在 $\vec{a}$ 副方向的向量方向范围，由证明 2 可得此时答案不会更优。

综上，不存在 $|\vec{a}+\vec{b}|>|\vec{a}|$。

### 证明 2：选取区间满足所有投影在最终向量正方向上。
请看 VCR。

![](https://cdn.luogu.com.cn/upload/image_hosting/rydmzhvm.png)

你有向量 $\vec{a}$ 和 $\vec{b}$，$\vec{c}=\vec{a}+\vec{b}$，其中 $\cos\left \langle \vec{a},\vec{b} \right \rangle < 0 $。

可以发现，$|\vec{c}|$ 不可能同时大于 $|\vec{a}|$ 和 $|\vec{b}|$，说明肯定不优。

那么通过以上两个证明就得到了最终的做法。
:::info[Code]
```
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
double pi=acos(-1),t=0;
long long n,x,y,ans;
struct wbx{
	double x,y;
	double tan;
}a[N];
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		a[i].tan=atan2(a[i].y,a[i].x);
	}
	sort(a+1,a+1+n,[](wbx x,wbx y){return x.tan<y.tan;});
	for(int i=1;i<=n;i++) a[i+n]=a[i],a[i+n].tan+=2*pi;
	for(int i=1,j=1;j<=2*n,i<=n;i++){
		while(j<=2*n && a[j].tan-a[i].tan<pi) x+=a[j].x,y+=a[j].y,ans=max(ans,x*x+y*y),j++;
		x-=a[i].x,y-=a[i].y,ans=max(ans,x*x+y*y);
	}
	cout<<ans<<".000";
	return 0;
}
```
:::
