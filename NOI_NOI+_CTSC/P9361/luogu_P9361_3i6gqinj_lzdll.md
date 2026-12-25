梦熊模拟赛考到了这道题，让我用 dijkstra 和针对随机数据的玄学判断骗到了 $50$ 分，然后老师讲完后发现这题并不难。这篇题解就算是在@[daniEl_lElE](https://www.luogu.com.cn/user/116664) 的[这篇题解](https://www.luogu.com.cn/article/4fjrunfw)的基础上进行补充。

## 做法

首先肯定不能直接建图了，我们看看题目有没有别的性质。我们可以看这张图片。

![](https://cdn.luogu.com.cn/upload/image_hosting/jlf26u95.png)

假设现在你要从 $x$ 走到 $y$，然后假设你现在要从第二行跳到第一行，那么你肯定要尽量往前跳，因为前面的点的下一步决策能够完全包含后面的点的下一步决策。也就是说我们只会从 $x$ 跳到 $m$ 场比赛中能到的最靠前的点。

## 倍增优化
但是一个一个跳非常慢，所以我们考虑倍增优化，使用 $f[i][j][l][k]$ 表示从第 $i$ 场比赛的第 $k$ 个人走 $2^l$ 步能走到的第 $j$ 场比赛最靠前的点是第几个。

我们只需要先把 $f[i][j][0][k]$ 全部求出来，然后再求出所有的 $f[i][j][0][l]$。对于每一组询问，我们直接看每一位需不需要即可。

这样说可能比较抽象。我们结合代码具体来看。首先，我们要求出 $f[i][j][0][k]$。


## 倍增预处理
这一部分比较简单，直接枚举 $i$ 和 $j$，跳一步就是 $k$ 后面所有点在其他 $j$ 中的最小位置，所以 $k$ 从后往前枚举，这样前面的 $k$ 就能包含后面的 $k$ 的所有决策了。

解释一下变量名，$a[k][i]$ 表示第 $k$ 场比赛的第 $i$ 个是谁，$b[k][ai]$ 表示第 $k$ 场中的 $ai$ 这个人是第几名。
```cpp
for(int k=1; k<=m; ++k) {
	for(int i=1; i<=n; ++i) {
		R(a[k][i]);
		b[k][a[k][i]]=i;
	}
}
memset(f,0x3f,sizeof f);
for(int i=1; i<=m; ++i) {
	for(int j=1; j<=m; ++j) {
		int nw=0x3f3f3f3f;
		for(int k=n; k>=1; --k) {
			nw=min(nw,b[j][a[i][k]]);
			f[i][j][0][k]=nw;
		}
	}
}
```

预处理完 $f[i][j][0][k]$，我们就可以算 $f[i][j][l][k]$ 了。

## 倍增

如果我们要算 $f[i][j][l][k]$，也就是从第 $i$ 场的第 $k$ 个人跳 $2^l$ 步能到达的第 $j$ 场的最靠前的位置。我们需要先通过 $2^{l-1}$ 步从 $i$ 跳到一个别的地方，然后在通过 $2^{l-1}$ 步从这个地方跳到 $j$。

```cpp
for(int l=1; l<=len; ++l) {
	for(int i=1; i<=m; ++i) {
		for(int p=1; p<=m; ++p) {
			for(int j=1; j<=m; ++j) {
				for(int k=1; k<=n; ++k) {
					f[i][j][l][k]=min(f[i][j][l][k],f[p][j][l-1][f[i][p][l-1][k]]);
				}
			}
		}
	}
}
```
## 处理询问

首先我们要判一步就能到的情况，只要 $x$ 在某一场的排名在 $y$ 之前就能一步跳到。
```cpp
while(q--) {
	int R(x),R(y);
	int flag=0,ans=0;
	for(int i=1; i<=m; ++i) {
		if(b[i][x]<b[i][y]) {
			flag=1;
			break;
		}
	}
	if(flag) {
		cout<<"1\n";
		continue;
	}
}
```

但是一步可能跳不到，这时我们要最小化步数。我们二进制枚举 $l$，然后判断跳 $2^l$ 能不能直接到，如果到不了就说明答案的二进制中从右往左第 $l+1$ 位一定为 $1$，答案加上 $2^l$。如果到不了我们就不管，所以最后一定还差一步跳到 $y$。我们最后再把 $ans$ 加上 $x$ 和将要跳到 $y$ 的那个点，答案就是 $ans+2$。

具体是怎么跳的呢，我们设 $p[i]$ 表示第 $i$ 场比赛之前能跳到的最前的，$np[i]$ 表示第 $i$ 场比赛能跳到的最前的。初始化 $p[i]=b[i][x]$，每一次使用 $f[i][j][l][p[i]]$ 更新 $np[j]$，表示从第 $i$ 场再跳 $2^l$ 次跳到第 $j$ 场最靠前的名次。最后如果需要这 $2^l$ 步，我们再使用 $np[i]$ 更新 $p[i]$ 即可。

```cpp
R(q);
while(q--) {
	int R(x),R(y);
	int flag=0,ans=0;
	for(int i=1; i<=m; ++i) {
		if(b[i][x]<b[i][y]) {
			flag=1;
			break;
		}
	}
	if(flag) {
		cout<<"1\n";
		continue;
	}
	for(int i=1; i<=m; ++i) {
		p[i]=b[i][x];
	}
	for(int l=len; l>=0; --l) {
		flag=0;
		for(int i=1;i<=m;++i){
			np[i]=0x3f3f3f3f;
		}
		for(int i=1; i<=m; ++i) {
			for(int j=1; j<=m; ++j) {
				np[j]=min(np[j],f[i][j][l][p[i]]);
			}
		}
		for(int i=1; i<=m; ++i) {
			if(np[i]<=b[i][y]) {
				flag=1;
			}
		}
		if(!flag) {
			ans+=(1<<l);
			for(int i=1; i<=m; ++i) {
				p[i]=np[i];
			}
		}
	}
		
	if(ans>n){
		cout<<"-1\n";
	}else{
		cout<<ans+2<<"\n";
	}
}
```

## 需要注意的地方

由于内存的连续性，我们把最大的放在最后一维可以减小常数，如果你把$f[i][j][l][k]$ 中 $k$ 这一维放在 $l$ 的位置，就会被卡常。

## 完整代码


完整代码太长了，我就放在[这里](https://www.luogu.me/paste/0kjpevks#)了。
