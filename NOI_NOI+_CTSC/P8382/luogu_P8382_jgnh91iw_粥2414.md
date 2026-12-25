~~一道毒瘤题。~~
# 思路
移动棋子的方式十分抽象，直接做肯定不行，考虑转换。

发现每次移动相当于把一个棋子，与连续的棋子块前的一个空格交换位置，于是考虑能否以空格的角度解决问题。（空格是指没有棋子的格子）

于是设 $f_i$ 表示右起第 $i$ 个空格左侧连续的棋子数。手动模拟可以发现，这样每次移动就转换为了一个阶梯 NIM。原因如下：

设选择移动的棋子右侧有 $x$ 个棋子，与它交换位置的空格为 $i$，那么移动后 $f_i\gets f_i-x$，$f_{i-1}\gets f_{i-1}+x$。

但是本题还有一点不同，胜利的条件是把棋子移动到最后一个格子，这显然不利于处理，考虑转换。

首先当有棋子在 $m-1$ 处时，先手必胜，特判即可。

然后对于其他情况，双方一定不会将棋子移动到 $m-1$ 处，除非无子可移。发现与普通阶梯 NIM 有相似之处。

于是设 $m-1$ 处的空格为第 $0$ 阶梯，因为最多移到这里。然后就是普通的阶梯 NIM 了。

注意到 $2\le m\le 10^9$，直接存不下，由于我们统计答案只考虑初始的情况，所以只需要存初始不为 $0$ 的数据即可。

然后考虑如何计算答案。

题目中对于 winning 操作的描述有歧义，事实上统计的是第一步的必胜走法有多少种。

首先对于有棋子在 $m-1$ 处的特殊情况，只要统计这个棋子块有多少个即可。

然后考虑一般情况。

以下的“位”指阶梯位。

设初始时奇数位的异或和为 $sum$。

当第一次移动奇数位时，设移动前后此处的棋子数分别为 $old$、$new$。显然有 $new<old$。新的异或和为 $sum\oplus old\oplus new$。若此操作合法，那么新异或和必须为 $0$，可得 $new=sum\oplus old$。检验是否小于 $old$ 即可。

当第一次移动偶数位时，设下一位移动前后地棋子数分别为 $old$、$new$，当前位的棋子数为 $x$。显然有 $old<new\le old+x$，同理可得 $new=sum\oplus old$。检验即可。

注意由于没人会移动第 $0$ 位的棋子，所以不考虑它。

然后就可以愉快地 AC 啦！
# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
inline ll read() {
	int x = 0, f = 1;
	char ch;
	while (((ch = getchar()) < 48 || ch > 57)&&ch!=EOF)if (ch == '-')f = -1;
	while (ch >= 48 && ch <= 57)x = x * 10 + ch - 48, ch = getchar();
	return x * f;
}
char __sta[1009], __len;
inline void write(ll x, bool bo) {
	if (x < 0)putchar('-'), x = -x;
	do __sta[++__len] = x % 10 + 48, x /= 10;
	while (x);
	while (__len)putchar(__sta[__len--]);
	putchar(bo ? '\n' : ' ');
}
const ll N=1e6+9;
ll m,n;
vector<pair<ll,ll>>a;//第几阶梯 前面连续的棋子数
ll pos[N];
ll ans;
int main(){
	m=read(),n=read();
	for(int i=1;i<=n;i++){
		pos[i]=read();
	}
	if(pos[n]==m-1){
		ans=1;
		for(int i=n-1;i>0;i--){
			if(pos[i]==pos[i+1]-1)ans++;
			else break;
		}
		write(ans,1);
	}else{
		for(int i=n;i>0;i--){
			ll sum=1;
			ll p=i;
			while((pos[i-1]==pos[i]-1)&&i>1){
				sum++;i--;
			}
			a.push_back(make_pair(m-pos[p]-(n-p)-2,sum));
		}
		ll sum=0;
		for(auto i:a){
			if(i.first%2==1){
				sum^=i.second;
			}
		}
		for(int i=0;i<a.size();i++){
			if(a[i].first==0)continue;
			if(a[i].first%2==1){
				if((sum^a[i].second)<a[i].second){
					ans++;
				}
			}else{
				ll pre=0;
				if(i>0&&a[i-1].first==a[i].first-1)pre=a[i-1].second;
				if((sum^pre)>pre&&(sum^pre)<=a[i].second+pre)ans++;
			}
		}
		write(ans,1);
//		for(int i=0;i<a.size();i++){
//			cout<<a[i].first<<' '<<a[i].second<<endl;
//		}
//		cout<<sum;
	}
	return 0;
}
```
