赛时跟队友讨论了很久，还是少考虑情况了，吃了一发罚时。

## 思路
$p$ 没有任何用，直接令 $p_i=i$。\
显然，如果存在一条长度为 $3$ 的链，其余点都可以挂上去。\
然后开始讨论构造这样一条链。

1. $a_1 \ge 2$：构造显然。
2. $a_1 = 1,a_2 \ge 1$。
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/uv1zwbfp.webp)
3. $a_1 = 1,a_2 = 0$：发现 $a_3 \ge 4$ 是有解的。
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/loak9uoa.webp)
4. $a_1 = 0,a_2 \ge 2,a_3 \ge 1$。
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/fwnhzst8.webp)
5. $a_1 = 0,a_2 = 1$：发现 $a_3 \ge 5$ 时有解。
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/4bcmwq4x.webp)
6. $a_1 = 0,a_2 = 0$：当 $a_3 \ge 7$ 时有解。
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/rknnt6ct.webp)
7. 剩下的无解，由于题目限制了 $n \ge 8$，所以只用判 $a_1 = a_3 =0$ 即可。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int T,n,a1,a2,a3,ff;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> T;
	while(T--) {
		cin >> n >> a1 >> a2 >> a3;ff=0;
		if(a1==0){
			if(a3==0) ff=1;
			else if(a2==0){
				cout << "1 6\n1 4\n1 8\n4 7\n8 3\n8 5\n5 2\n";a3-=7;
				for(int i=1,o=4;i<=a3;i++,o=5-o) cout << o << " " << i+8 << '\n';
			}else if(a2==1){
				cout << "1 7\n1 5\n1 3\n7 4\n3 6\n6 2\n";a3-=5;
				for(int i=1,o=3;i<=a3;i++,o=4-o) cout << o << " " << i+7 << '\n';
			}else{
				cout << "1 3\n1 4\n4 2\n";a2-=2,a3-=1;
				for(int i=1;i<=a2;i++) cout << "1 " << i+4 << '\n';
				for(int i=1,o=3;i<=a3;i++,o=4-o) cout << o << " " << i+a2+4 << '\n';
			}
		}else if(a1==1){
			if(a2==0){
				cout << "1 4\n1 2\n1 6\n2 5\n6 3\n";a3-=4;
				for(int i=1,o=2;i<=a3;i++,o=3-o) cout << o << " " << i+6 << '\n';
			}else{
				cout << "1 2\n";
				for(int i=1;i<=a2;i++) cout << "1 " << i+2 << '\n';
				for(int i=1,o=2;i<=a3;i++,o=3-o) cout << o << " " << i+a2+2 << '\n';
			}
		}else{
			for(int i=1;i<=a1;i++) cout << i << " " << i+1 << '\n';
			for(int i=1;i<=a2;i++) cout << a1 << " " << i+a1+1 << '\n';
			for(int i=1,o=a1-1;i<=a3;i++,o=a1+a1-1-o) cout << o << " " << i+a1+a2+1 << '\n';
		}
		if(!ff){
			for(int i=1;i<=n;i++) cout << i << " ";
			cout << '\n';
		}else puts("-1");
	}
	return 0;
}
```

:::
