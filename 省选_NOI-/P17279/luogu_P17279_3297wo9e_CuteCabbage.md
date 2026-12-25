很有趣的题目，每个部分都非常有意思，需要找到每个部分的特征。

### d=1

$d=1$ 的特点就是每个答案格子只能与一个格子相连，因为所有格子都是联通的，故考虑弄成一个整体上挂着答案格子。

考虑以下排列：

```cpp
 #
###
 #
###
```

可以做到前四个凑出三个，后面每多四个再凑出两个，若有剩的仅能再凑出一个，$n < 4$ 特判。

```cpp
void solve1(){
	if(n<=4){
		if(n==1)cout<<"0\n";
		else if(n==2)cout<<"2\n";
		else if(n==3)cout<<"2\n";
		else cout<<"3\n";
	}
	else{
		ans=1+n/4*2,n%=4;
		if(n!=0)ans++;
		cout<<ans<<"\n";
	}
}
```

### d=2

$d=2$ 的特征是每个答案各自都需要与两个格子相连，转变成图即答案节点度数为 $2$，发现这是环的特征。

考虑把所有黑格子围成一个环，但是这至少需要八个黑格：

```cpp
###
# #
###
```

且需要格子数量是偶数，故特判 $n\le7$ 和奇数，但是注意 $n=7$ 的情况：

```cpp
 ##
###
##
```

该方法可以做到答案为 $6$。

奇数的情况还需要讨论，考虑把 $n=7$ 的情况融入环：

```cpp
  ##
####
# #
###
```

发现至少需要 $11$ 个格子，故若 $n\ge 11$ 输出 $n-1$，否则输出 $n-2$。

```cpp
void solve2(){
	if(n<8){
		if(n==1)cout<<"0\n";
		else if(n==2)cout<<"0\n";
		else if(n==3)cout<<"1\n";
		else if(n==4)cout<<"4\n";
		else if(n==5)cout<<"3\n";
		else if(n==6)cout<<"4\n";
		else cout<<"6\n";
	}
	else{
		if(n%2==0)cout<<n<<"\n";
		else if(n<11)cout<<n-2<<"\n";
		else cout<<n-1<<"\n";
	}
}
```

### d=3

$d=3$ 的特征为答案格子有仅有一段没有格子，发现矩形边缘的格子满足该条件。

故特判 $n\le 4$，除 $4$ 输出 $1$ 以外其余输出 $0$。

其余情况排列方式如下：

```cpp
#
##
##
##
```

故输出 $n-4$。

```cpp
void solve3(){
	if(n==1)cout<<"0\n";
	else if(n==2)cout<<"0\n";
	else if(n==3)cout<<"0\n";
	else if(n==4)cout<<"1\n";
	else cout<<n-4<<"\n";
}
```

### d=4

$d=4$ 的特征即答案格子被完全包围，即求能围成的最大闭合图形的内部格子数量。

根据小学数学可得面积一定正方形周长最短，故考虑正方形，但注意：

```cpp
###
###
###
```

我们所说的正方形并非上述情况的正方形，因为这种正方形角上的格子是完全浪费的，故我们所说的正方形是下面这种：

```cpp
  #
 ###
#####
 ###
  #
```

即先放一个格子，再用格子包围格子，循环往复直至格子不够。

考虑剩下的格子怎么操作。发现一条边能包住的格子数量为剩下的格子数量减一，但是前提是该边的格子数量足够，故一条边一条边地判断。但是注意由于角上的格子的特殊性，故第一条边实际上能提供的格子数量是不包含两个角的，接下来两条边提供的格子数量仅包含一个角，最后一条边提供的格子数量才包含剩下的两个角，更具体的建议手玩一下。

但是直接跑的话复杂度是 $O(T\sqrt n)$ 的，会超时，故提前预处理中间的正方形部分，这样只需要二分一下便能仅使用 $\log n$ 的时间处理完中间的正方形部分了，外面边的处理是常数级别的，具体的处理看代码，最终复杂度 $O(T \log n)$，可以通过。

```cpp
void solve4(){
	if(n<5)cout<<"0\n";
	else{
		int sum=lower_bound(a+1,a+22363,n)-a-1;
		ans=b[sum],n-=a[sum],sum*=4;
		if(n>=sum/4-1)n-=sum/4-1,ans+=max(0ll,sum/4-2);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4)n-=sum/4,ans+=max(0ll,sum/4-1);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4)n-=sum/4,ans+=max(0ll,sum/4-1);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4+1)n-=sum/4+1,ans+=max(0ll,sum/4);
		else ans+=max(0ll,n-1),n=0;
		cout<<ans<<"\n";
	}
}
void init(){
    a[1]=1,b[1]=0;
	int sum=4;
	for(int i=2;;i++){
		b[i]=b[i-1]+(sum-4);
		if(i==2)b[i]++;
		a[i]=a[i-1]+sum,sum+=4;
		if(a[i]>1000000000)break;
	}
}
```

### 总

个人体验感觉：$d=4>d=2>d=3>d=1$

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,n,d,ans,a[10000010],b[10000010];
void solve1(){
	if(n<=4){
		if(n==1)cout<<"0\n";
		else if(n==2)cout<<"2\n";
		else if(n==3)cout<<"2\n";
		else cout<<"3\n";
	}
	else{
		ans=1+n/4*2,n%=4;
		if(n!=0)ans++;
		cout<<ans<<"\n";
	}
}
void solve2(){
	if(n<8){
		if(n==1)cout<<"0\n";
		else if(n==2)cout<<"0\n";
		else if(n==3)cout<<"1\n";
		else if(n==4)cout<<"4\n";
		else if(n==5)cout<<"3\n";
		else if(n==6)cout<<"4\n";
		else cout<<"6\n";
	}
	else{
		if(n%2==0)cout<<n<<"\n";
		else if(n<11)cout<<n-2<<"\n";
		else cout<<n-1<<"\n";
	}
}
void solve3(){
	if(n==1)cout<<"0\n";
	else if(n==2)cout<<"0\n";
	else if(n==3)cout<<"0\n";
	else if(n==4)cout<<"1\n";
	else cout<<n-4<<"\n";
}
void solve4(){
	if(n<5)cout<<"0\n";
	else{
		int sum=lower_bound(a+1,a+22363,n)-a-1;
		ans=b[sum],n-=a[sum],sum*=4;
		if(n>=sum/4-1)n-=sum/4-1,ans+=max(0ll,sum/4-2);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4)n-=sum/4,ans+=max(0ll,sum/4-1);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4)n-=sum/4,ans+=max(0ll,sum/4-1);
		else ans+=max(0ll,n-1),n=0;
		if(n>=sum/4+1)n-=sum/4+1,ans+=max(0ll,sum/4);
		else ans+=max(0ll,n-1),n=0;
		cout<<ans<<"\n";
	}
}
void init(){
    a[1]=1,b[1]=0;
	int sum=4;
	for(int i=2;;i++){
		b[i]=b[i-1]+(sum-4);
		if(i==2)b[i]++;
		a[i]=a[i-1]+sum,sum+=4;
		if(a[i]>1000000000)break;
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t;
	init();
	while(t--){
		cin>>n>>d,ans=0;
		if(d==1)solve1();
		if(d==2)solve2();
		if(d==3)solve3();
		if(d==4)solve4();
	}
	return 0;
}
```
