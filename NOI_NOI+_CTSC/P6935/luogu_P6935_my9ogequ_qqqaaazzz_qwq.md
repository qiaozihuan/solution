分享一种，很好写的做法。

每次都会将黑色边框往外扩一格，这是显然的，然后我们思考怎么向前推进一次。

有一个奇妙的 dp，感觉并不是很好想到，就是：

$$
g_{i,j}=\bigoplus_{x=i-2}^i \bigoplus_{y=j-2}^j g_{x,y}
$$

从左上角递推到右下角，就能得到上一轮**向左上角平移一次的样子**（证明方法大概就是，考虑上一次最左上角的黑格子，它的值肯定是对的，然后全都对了）。

如果说 $g$ 数组的最后两行和最后两列全是 $0$，那再好不过了，直接做下一轮就行了。否则说明有一个 bug，这个 bug 会对 $g$ 数组造成这样的影响：

```
110110110...
110110110...
000000000...
110110110...
110110110...
000000000...
110110110...
110110110...
000000000...
............
```

找到 bug 的位置成为了最关键的部分，但是实际上我们只需要将目光放到 $g$ 数组最后两行和最后两列，**并找到最靠左的 $1$ 和最靠上的 $1$**，记录他们的交点，就是 bug 的位置，因为这个 bug 必定会对最后两行造成影响，也会对最后两列造成影响，所以这样是正确的。

那么直接模拟就行了，时间复杂度 $\Theta(\min(n,m)nm)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(false);cin.tie(0)
using namespace std;
/*
by qqqaaazzz
*/
int n,m;
int a[510][510];
int g[510][510];

signed main()
{
	cin >> m >> n;
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			char qaq;
			cin >> qaq;
			a[i][j] = (qaq=='#'? 1:0);
		}
	}
	while(n>=3&&m>=3){
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				g[i][j] = a[i][j];
				for (int x=0;x<=2;x++){
					for (int y=0;y<=2;y++){
						if(i-x>=1&&j-y>=1&&(x||y)) g[i][j] ^= g[i-x][j-y];
					}
				}
			}
		}
		//尝试把 g 削 
		int l = 1e9,r = 1e9;
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				if(i>=n-1||j>=m-1){
					if(g[i][j]){
						l = min(l,j);
						r = min(r,i);
					}
				}
			}
		}
		for (int i=r;i<=n;i++){
			for (int j=l;j<=m;j++){
				int a = i-r;
				int b = j-l;
				if(a%3!=2&&b%3!=2) g[i][j] ^= 1;
			}
		}
		bool ok = 1;
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				if(i>=n-1||j>=m-1){
					if(g[i][j]){
						ok = 0;
					}
				}
			}
		}
		if(!ok) break;
		
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				a[i][j] = g[i][j];
			}
		}
		n -= 2;
		m -= 2;
	}
	int lx = 1e9,rx = 0,ly = 1e9,ry = 0;
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			if(a[i][j]){
				lx = min(lx,i);
				rx = max(rx,i);
				
				ly = min(ly,j);
				ry = max(ry,j);
			}
		}
	}
	if(lx>rx||ly>ry){
		cout << "#\n";//至少要有一个 #
		return 0;
	}
	for (int i=lx;i<=rx;i++){
		for (int j=ly;j<=ry;j++){
			cout << (a[i][j]? '#':'.');
		}
		cout << "\n";
	}
	return 0;
}
```
