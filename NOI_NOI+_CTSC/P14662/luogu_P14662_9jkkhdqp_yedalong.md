[![](https://img.shields.io/badge/Luogu-P14662-blue?style=for-the-badge\&logo=luogu)](https://www.luogu.com.cn/problem/P14662)
[![](https://img.shields.io/badge/Luogu-Solution-blue?style=for-the-badge\&logo=luogu)](https://www.luogu.com.cn/article/9jkkhdqp)\
考场上只拿到了 $n\bmod 4=3$ 和 $n\bmod 4=1$ 的分，现在回过头来看，剩下的部分也不是特别难。

## Solution

观看数据范围，很容易发现这道题目肯定是 Ad-hoc，我们要构造一个满足要求的方案。

题目说的异或和，我们用人脑很难算，于是去打个表，把对于每个 $i$，$1\oplus2\oplus⋯\oplus i$ 的值打出来。

```
表：
1 1
3 2
0 3
4 4
1 5
7 6
0 7
8 8
1 9
11 10
0 11
12 12
1 13
15 14
0 15
16 16
1 17
19 18
0 19
20 20
```

我们可以发现异或和十分的有规律，每四个为一组，分别为 $1,i+1,0,i$，这时候就变成了愉快的分类讨论了。

**本道题的重要思想：将 $1$ 到 $n$ 分成几组，使得这几组异或和相同，然后将不同组的所有数字两两相连即可。**

举个例子，如果将 $1$ 和 $2$ 一组，$3$ 和 $4$ 一组，连边应为：

```
1-3
1-4
2-3
2-4
```

相同组的数字不应连边。

至于该做法的正确性，读者自证不难。

特判掉 $n=1$ 和 $n=2$ 的情况，不参与接下来的分类讨论。

1. $n\bmod4=1$\
   该情况满足 $1\oplus2\oplus⋯\oplus n=1$。\
   考虑分为多组异或为 $1$ 的，$1$ 自己一组，剩下的数字有偶数个，相邻的数字两两组队即可，但是这个组队得从 $2$ 开始组队。
2. $n\bmod4=2$\
   该情况满足 $1\oplus2\oplus⋯\oplus n=n+1$。\
   有一种分法，就是分成三组异或和为 $n+1$ 的，满足整体异或和为 $n+1$。
   考虑将 $n$ 和 $1$ 扔一起，因为 $n$ 在这种情况下为偶数，满足异或和为 $n+1$。这时候的 $n-1$ 为 $4$ 的倍数加 $1$，因此可以保证二进制下的第二位一定为 $0$，因此 $n-1$ 和 $2$ 异或保证为 $n+1$。然后剩下的所有数字为一组即可。
3. $n\bmod4=3$\
   该情况满足 $1\oplus2\oplus⋯\oplus n=0$。\
   最简单的一种情况。\
   将原式转换一下即为 $1\oplus2\oplus⋯\oplus n-1=n$。\
   因此 $n$ 一组，剩下的 $1$ 到 $n-1$ 为一组即可。
4. $n\bmod4=0$\
   该情况满足 $1\oplus2\oplus⋯\oplus n=n$。\
   参考第二种情况，考虑分成三组 $n$。
   第一组肯定是 $n$ 自己，第二组发现很难找得到。考虑将 $n$ 拆位，将 $n$ 表示成几个二的幂家和的形式，这样这几个二的幂的异或和就能保证是 $n$ 了，剩下的数字也能保证异或和为 $n$。但是如果 $n$ 自己是二的幂，就会发现按照上面的方法分第一组和第二组都是 $n$，因此该情况无解。

## AC code

依旧稳定屎山，不建议观看，建议看上面的分讨部分。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
int T,n;
bool pd[11];
int main(){
    cin>>T;
    while(T--){
        cin>>n;
        if(n%4==3){
            cout<<n-1<<'\n';
            for(int i = 1;i<n;i++) cout<<i<<' '<<n<<'\n';
        }
        else if(n%4==1){
        	vector<pair<int,int>> ans;
        	for(int i = 1;i<=n;i++)
        		for(int j = i+2-(i+2)%2;j<=n;j++)
        			ans.push_back({i,j});
        	cout<<ans.size()<<'\n';
        	for(auto t:ans)
        		cout<<t.x<<' '<<t.y<<'\n';
        }
        else if((1<<__lg(n))==n) cout<<"-1\n";
        else if(n%4==2){
        	vector<pair<int,int>> ans;
            for(int i = 2;i<n;i++) ans.push_back({1,i}),ans.push_back({n,i});
            for(int i = 3;i<=n-2;i++) ans.push_back({i,n-1}),ans.push_back({i,2});
            cout<<ans.size()<<'\n';
         	for(auto t:ans)
         		cout<<t.x<<' '<<t.y<<'\n';
		 }
        else if(n%4==0){
        	vector<pair<int,int>> ans;
        	memset(pd,0,sizeof pd);
        	for(int i = 10;i>=0;i--) if((n&(1<<i))) pd[i]=1;
        	for(int i = 1;i<n;i++) ans.push_back({n,i});
			for(int i = 1;i<n;i++){
				bool flag=0;
				for(int j = 0;j<=10;j++) if(pd[j]&&i==(1<<j)) flag=1;
				if(flag) continue;
				for(int j = 0;j<=10;j++) if(pd[j]) ans.push_back({(1<<j),i}); 
			} 
            cout<<ans.size()<<'\n';
         	for(auto t:ans)
         		cout<<t.x<<' '<<t.y<<'\n';
        }
		else cout<<"0\n";
    }
    return 0;
}
```
