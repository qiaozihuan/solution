好玩吗？好像吧。

考虑从后往前一点点加数。

只有 ```012``` 比较良心。

考虑一个东西作为答案，它肯定是单个数字的重复，要不然肯定可以删去两个数位，使它更优。

假设当前 $0,1,2$ 的个数分别是 $C_0,C_1,C_2$，则有 $l=C_0+C_1+C_2$。

当一个数字很多的时候，也就是，耗尽另外两个数都无法把它完全删光的时候，我们的答案只能是一串这个数字。

考虑这个串多长。

由上面答案的性质，容易推导出是 $\max(C)-(l-\max(C))=2\times \max C-l$。

然后考虑当前势均力敌。

若当前 $l$ 是偶数，我们总有一种方法全部消光。

如何证明？可以贪心的考虑，每次消除 $C_{\max}$ 和另外一个数字。这种情况下其实也能反推出上面的式子。

然后，我们又考虑到 ```0``` 拼上一个偶数长度后缀肯定也是 $0$，并且这个 $0$ 是**可保留的**。

所以我们现在考虑，对于 $1$ 或 $2$ 开头的长度为奇数的后缀怎么处理。

按照上述贪心的想法，容易发现最后一定只会剩下一个数字。

再贪心一下，$2$ 肯定不会被保留，因为我完全可以先消灭所有 $2$，这样答案至多是 $1$。

所以我们只需要在 $0/1$ 之间取舍就好。

什么时候能取到 $0$？

考虑上述**可保留的** $0$，它们的后缀肯定是能被消除干净的。

除此之外，$0$ 的数量远超 $1,2$ 时，也可以保留下奇数位置的 $0$（偶数后缀默认消光，统一为奇数）。

设一个可保留的 $0$ 的长度为 $l_p$。

自然有 $l-l_p\equiv 0 \pmod 2$。

也就是说我们只需要检查一下中间这段能不能消干净就行。由于是偶数，所以只需要保证没有 $1/2$ 占比过高就可以。

这咋办呢？

用上面的式子，实际上就是要求：

$$2 \times (C_x-C^{'}_x)>l-l_p$$

不成立。

拆一下，也就是 $2\times C_x-l > 2\times C^{'}_x -l_p$ 对于 $x\in{\{1,2\}}$ 不成立。

拿树状数组维护并 check 就好。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[1000005];
int cnt[3];

int d[1000005];
int sum;
struct node{
	int tree[400005];
	inline int lowbit(int x){
		return x&(-x);
	}
	inline void add(int p,int x){
		cout<<p<<endl;
		for (int i=p;i<=400000;i+=lowbit(i)){
			tree[i]+=x;
		}
		return;
	}
	inline int ask(int p){
		cout<<"?"<<p<<endl;
		int res=0;
		for (int i=p;i;i-=lowbit(i)){
			res+=tree[i];
		}
		return res;
	}
}T1,T2;


inline void calc(int x,int len){
	d[1]+=x;
	d[len+1]-=x;
	return;
}

signed main(){
	cin>>n;
	for (int i=1;i<=n;i++){
		char c;
		cin>>c;
		a[i]=(int)(c-'0');
	}
	for (int i=n,len=1;i>=1;i--,len++){
		cnt[a[i]]++;
		int v1=2*cnt[1]-len;
        int v2=2*cnt[2]-len;
        
		if (v1>0){
			calc(1,2*cnt[1]-len);
			continue;
		}
		if (v2>0){
			calc(2,2*cnt[2]-len);
			continue;
		}
		if (len%2==0){
			continue;
		}
		if (!a[i]){
			T1.add(v1+n+1,1);
			T2.add(v2+n+1,1);
			sum++;
			continue;
		}
		
		if (T1.ask(v1+n)+T2.ask(v2+n)==sum){
			calc(1,1);
		}
	}
	for (int i=1;i<=1000000;i++){
		d[i]=d[i-1]+d[i];
	}
	for (int i=1;i<=1000000;i++){
		d[i+1]+=d[i]/10;
		d[i]%=10;
	}
	int flag=0;
	for (int i=1000000;i>=1;i--){
		if (!flag && d[i]==0){
			continue;
		}
		flag=1;
		cout<<d[i];
	}
	if (!flag){
		cout<<0;
	}
	return 0;
} 
```
