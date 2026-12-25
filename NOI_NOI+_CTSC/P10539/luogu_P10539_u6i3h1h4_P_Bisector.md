做这个题的时候不知道为什么想到了 P4581。我们注意到 P4581 为了避免算重使用了 $\min$ 和 $\max$ 。而这一题我们也可以考虑为了避免丢失选择某种运算 $\oplus$ 满足 $A\oplus A=A$。不知道 $\min$ 和 $\max$ 能不能做，反正我选用了按位或。为了方便书写，我们定义 $\text{or}$ 为按位或，$\text{and}$ 为按位与，Alice 得到的数为 $x$。

考虑使用一些偏招给每个点赋一个点权。虽然 Alice 和 Bob 不能互相通讯，但是可以先预留一个“密码本”，即使用同样的方法生成一个数列。接着我们给每一条边赋一个边权。我们定义边权为两端的点的按位与的值。（考虑到按位或这种东西完全不可逆，那么假如某个点的点权为 $f_i$，并且 $x\ \text{or}\ f_i $ 不等于 $x$ ，那么我们就可以考虑一些方法把 $f_i$ 中无法利用的位消掉。于是我们想到了按位与。比较暴力地，我们可以考虑让这个点和点权为 $0$ 的点连边。）那么我们就默认 $x$ 为所有边的边权按位或得到的结果。

接下来就简单了。对于第 $i$ 个点，我们找到所有 $j$ 满足 $j<i$ 且 $f_i \ \text{and}\ f_j=f_i \ \text{and}\ f_j\ \text{and} \ x$（注意到只有这样的边才合法），然后从中随机选一条并连上。当 Bob 拿到这棵“残树”的时候，直接考虑各边，计算出边权按位或的值即可。

注意到为了保证有解，我们可以将第一个点的点权设为 $0$。

#

以下是一些不知道哪些有用哪些没有用的优化。

首先我们设置一大部分点权为 $2$ 的整数次幂。这样大多数有 $x\ \text{or}\ f_i $ 不等于 $x$ 的 $i$ 也可以和这一部分点连边。

其次我们设置一大部分点权只有两个二进制位不等于 $0$。理由同上。

接下来我们设置一个奇怪的数字，在接到 $x$ 之后用 $x$ 按位异或上这个数字，最后得出 $x$ 以后再按位异或回去。防止没有良心的出题人来卡。（实测这个似乎没用）

#

代码如下：

```cpp
#include <vector>
#include<iostream>
#include<stdlib.h>
#define B __int128
using namespace std;
typedef long long ll;
ll x;
long long setN(int n);
long long key=911451419198105432ll;
long long f[5050];
void createf(){
    f[1]=0;
    for(int i=2;i<=500;i++){
    	f[i]=(1ll<<(i%63));
	}
	f[501]=1;
	for(int i=501;i<=1000;i++){
		f[i]=((__int128)(f[i-1])*257+1)%key;
	}
	for(int i=1001;i<=1250;i++){
		f[i]=(1ll<<(f[i-250]%63))|(1ll<<(f[i-500]%63));
	}
	for(int i=1251;i<=5000;i++){
		f[i]=((B)(f[i-114])*(B)257+(B)(f[i-514])*752+f[i-1])%key;
	}
} 
vector<pair<int, int> >Alice(){
    x=setN(5000);
    int n=5000; 
    x^=key;
    createf();
    vector<pair<int,int> >ans;
    for(int i=2;i<=n;i++){
    	vector<int>ok; 
    	for(int j=1;j<i;j++){
    		if((f[i]&f[j])==(f[i]&f[j]&x)){
    			ok.push_back(j);
			}
		}
		int r=rand()%ok.size();
		ans.push_back(make_pair(i,ok[r]));
	}
	return ans;
}
ll Bob(vector<pair<int, int> >v){
    x=0;
    createf();
    for(int i=0;i<v.size();i++){
    	x|=(f[v[i].first]&f[v[i].second]);
	}
	return x^key;
}
```
