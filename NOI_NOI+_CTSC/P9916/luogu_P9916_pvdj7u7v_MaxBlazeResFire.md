来一个赛时想到，但没完全想到的一个不太一样的做法。

假设我们现在一个一个判定，给出一个构造：依次往 $Q$ 中加入 $a_1,2a_1a_2,4a_1a_2a_3,8a_1a_2a_3a_4,\cdots$，第一次出现 $<0$ 时，该数就是答案。

证明考虑数学归纳法：前 $i$ 个 $a$ 都是正数，$S_i=a_1(1+2a_2(1+2a_3(\cdots)))$ 为正数，而 $S_{i+1}$ 形如在 $S_i$ 最里层添加项 $1+2a_{i+1}$。来自如果该项发生突变，可以通过之前都是正数推得每个内嵌的括号内部都为非负数，说明 $a_{i+1}<0$。为什么要 $2$ 的系数？如果只有 $1$ 的系数的话，我们发现推几项只能依次得到括号内部 $\geq 0,\geq -1,\geq -2,\cdots$ 的弱结论，这显然是不够的。

这个构造消耗的询问次数很显然为 $2^t-1$，其中 $t$ 为项数。而最后一项不用检查，可以优化到 $2^{t-1}-1$。

注意到可以利用可重集的性质直接将一串数打包为一个新集合，从而我们可以构造新的检测序列 $a$，缩小 $t$ 来得到更优的解。具体来说，我们可以每次将待检查的区间从中间劈开，取一半数的乘积作为新的 $a$，并立即判定答案出现在区间的左侧或右侧。这样就可以做到 $O(n)$ 次询问，但是最坏情况下会有 $2n$ 次操作，因为 $t=2^{\lceil\log n\rceil}$，这个上取整直接让我们的梦想破灭，于是赛时死磕在 $60$ 分走不下去了。

赛后猛然发现，完全可以将构造改为 $a_1,a_1a_2,2a_1a_2a_3,4a_1a_2a_3a_4,\cdots$，只是在判定左右侧时额外加入一些细节，其它完全无伤大雅。询问数量砍掉一半，可以通过。

~~（赛时怎么就没想到呢？）~~ 

```cpp
#include<bits/stdc++.h>
using namespace std;

int n,k,lst;
char s[2];

vector<int> S;

inline void Q(){ printf("? %d",(int)S.size()); for( int ele : S ) printf(" %d",ele); puts(""); fflush( stdout ); }

void conquer( int l , int r , int f , int rcnt ){
	if( l == r ){ printf("! %d\n",l); fflush( stdout ); return; }
	int mid = ( l + r ) >> 1;
	for( int i = mid + 1 ; i <= r ; i ++ ) S.emplace_back( i );
	for( int i = 1 ; i <= ( f == -1 ? 1 : ( 1 << f ) ) ; i ++ ) Q(),scanf("%s",s + 1);
	int cp = s[1] == '+' ? 1 : ( s[1] == '0' ? 0 : -1 );
	if( cp > lst || ( cp == lst && cp == 1 ) ){ lst = cp; if( rcnt == -1 ) conquer( mid + 1 , r , f + 1 , 1 ); else conquer( l , mid , f + 1 , 1 ); }
	else{ lst = cp; if( rcnt == 1 ) conquer( mid + 1 , r , f + 1 , -1 ); else conquer( l , mid , f + 1 , -1 ); }
}

inline void solve(){
	scanf("%d%d%d",&n,&k,&n);
	lst = 1; S.clear(); conquer( 1 , n , -1 , 1 );
}

signed main(){
	int testcase; scanf("%d",&testcase);
	while( testcase -- ) solve();
	return 0;
}
```
