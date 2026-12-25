# 前话：

第一次写这种数论高难题的题解挺紧张的……毕竟好多知识点是接触了这道题才稍微懂点，但是还是在艰难的推式子艰难的看题解艰难的做出题后艰难的做出了写题解这个决定。

# 题意：

给定 $a,b,c,d$，让你自己调整 $p,q,r,s$ 的值，求 $M=\min(\Big|\left(a^2+b^2\right)\left(p^2+q^2\right)+\left(c^2+d^2\right)\left(r^2+s^2\right)+2\big(ac+bd\big)\big(pr-qs\big)+2\big(bc-ad\big)\big(ps+qr\big)\Big|)$，并给出此时的 $p,q,r,s$。（如果认为表达不清见谅，或者看[题目描述](https://www.luogu.com.cn/problem/P6299)）

# 思路：

很容易想到推式子，这种题一般来说先考虑化简题目的式子。

我们开始吧！

首先是原式：

$$
M=\Big|\left(a^2+b^2\right)\left(p^2+q^2\right)+\left(c^2+d^2\right)\left(r^2+s^2\right)+2\big(ac+bd\big)\big(pr-qs\big)+2\big(bc-ad\big)\big(ps+qr\big)\Big| 
$$

我们发现前面的画风和后面格格不入，所以我们把它化简成这样：

$$
M=\Big|\left(ap+cr\right)^2+\left(aq-cs\right)^2+\left(bp+dr\right)^2+\left(bq-ds\right)^2+2\big(bc-ad\big)\big(ps+qr\big)\Big| 
$$

~~注意到作者这个小蒟蒻推到这里就推不动了后面都是看题解理解的。~~

我们再做一些更深的因式分解：

$$
M=\Big|\left(ap+bq+cr-ds\right)^2+\left(-aq+cs+bp+dr\right)^2\Big| 
$$

都能点开这一题了，应该不会看不出来上面两个都被二次幂包裹的式子值应该不会小于 $0$ 吧？

所以我们消掉绝对值。

$$
M=(ap+bq+cr-ds)^2+(-aq+cs+bp+dr)^2 
$$

好了我当时第一遍看题解能看懂的结束了~~开始说梦话了。~~

接下来，我们想到复数的模的公式 $\Big|a+bi\Big|=\sqrt {a^2+b^2}$，容易得知 $\Big|a+bi\Big|^2={a^2+b^2}$ 。看到这道题我们化解到这一步的式子，可以接着这么做：

$$
M=\Big|(ap+bq+cr-ds)+(-aq+cs+bp+dr)i\Big|^2
$$

这一步真的很绝，翻了很多定义才看懂。

设定 $A=a+bi,B=c+di,x=p-qi,y=r+si$，简单推一下可以得知 $Ax+By=(ap+bq+cr-ds)+(-ap+bp+cs+dr)i$，然后我们就可以再次进行化简：$M=\Big|Ax+By\Big|^2$。

那我们就求 $\Big|Ax+By\Big|$ 的最小值就可以了。

注意到 $\Big|Ax+By\Big|$ 和某个东西长得非常像，没错！就是扩展欧几里得中的 $Ax+By=1$。

那么这个题就转化为扩展欧几里得的题目了，直接在复数域上做带余除法就可以了。（我太蒟蒻说不清，如果不会做就去楼上楼下看看吧 QWQ）

# AC code：

```cpp
#include<bits/stdc++.h>
using namespace std;
long long ans;
struct stu{
	long long x,y;
	stu operator+(const stu &a)const{
		stu tmp;
		tmp.x=x+a.x;
		tmp.y=y+a.y;
		return tmp;
	}
	stu operator-(const stu &a)const{
		stu tmp;
		tmp.x=x-a.x;
		tmp.y=y-a.y;
		return tmp;
	}
	stu operator*(const stu &a)const{
		stu tmp;
		tmp.x=x*a.x-y*a.y;
		tmp.y=x*a.y+y*a.x;
		return tmp;
	}
	stu operator/(const stu &a)const{
		stu tmp;
		long double A=x,B=y,C=a.x,D=a.y;
		tmp.x=round((A*C+B*D)/(C*C+D*D));
		tmp.y=round((B*C-A*D)/(C*C+D*D));
		return tmp;
	}
	stu operator%(const stu &a)const{
		stu qm;qm.x=x,qm.y=y;
		stu ret=(qm/a)*a;
		stu tmp;
		tmp.x=x-ret.x;
		tmp.y=y-ret.y;
		return tmp;
	}
};
void exgcd(stu a,stu b,stu &x,stu &y){
	if(b.x==0&&b.y==0){
		ans=a.x*a.x+a.y*a.y;
		x.x=1,x.y=0;
		return;
	}
	exgcd(b,a%b,x,y);
	stu t=x;x=y;y=t-a/b*y;
}
int main(){
	stu A,B,x,y;
	cin>>A.x>>A.y>>B.x>>B.y;
	exgcd(A,B,x,y);
	cout<<x.x<<' '<<-x.y<<' '<<y.x<<' '<<y.y<<' '<<ans<<endl;
	return 0;
}
