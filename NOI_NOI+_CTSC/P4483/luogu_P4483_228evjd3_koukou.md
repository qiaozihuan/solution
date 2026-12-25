这个题一看就不那么正经。首先根据数字直觉，我们猜测答案不会很多，于是写个暴力挂本地跑，我本地只需要 $4$ 秒测出来共 $127034$ 组解。

然后你这个表直接贴上去肯定是不现实的，代码长度会爆，而且如果你电脑性能不行会直接卡死。

如果有整张表那么查询复杂度是 $O(1)$ 的，考虑类似分块的思想，平衡一下代码长度与查询复杂度。

具体的，设一个阈值 $B$，每隔 $B$ 个把一个答案放进表中，那么枚举的时候直接找到最近的一个位置，把剩下的枚举完即可，这样代码长度会减小很多。

注意这个 $B$ 不能太小也不能太大，我最开始取 $B=40$ 粘贴的时候很卡，取 $B=500$ 被卡了，一怒之下取 $B=222$ 才通过，跑得挺快的。

暴力代码很容易实现不贴了，放一个去掉表之后的代码。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define foh(i) for(int i = 0; i < 24; i++)
#define fom(i) for(int i = 1; i < 60; i++) 
using namespace std;
typedef long long ll;
const int B = 222;
const int N = 127034; 
const int t[][6] = /* wqawaqwawaqwq */; 
int k, tot;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> k;
	if(k > N) 
	{
		cout << -1;
		return 0;
	}
	int b = (k - 1) / B, need = (k - 1) % B;
	int H1 = t[b][0], M1 = t[b][1], H2 = t[b][2], M2 = t[b][3], H3 = t[b][4], M3 = t[b][5];
	foh(h1)
    {
    	fom(m1)
		{
			foh(h2)
			{
				fom(m2)
				{
					foh(h3)
					{
						fom(m3)
						{
							if(h1 < H1) continue;
							if(h1 == H1 && m1 < M1) continue;
							if(h1 == H1 && m1 == M1 && h2 < H2) continue;
							if(h1 == H1 && m1 == M1 && h2 == H2 && m2 < M2) continue;
							if(h1 == H1 && m1 == M1 && h2 == H2 && m2 == M2 && h3 < H3) continue;
							if(h1 == H1 && m1 == M1 && h2 == H2 && m2 == M2 && h3 == H3 && m3 < M3) continue;
							int H = h1 + h2 + h3 + (m1 + m2 + m3) / 60, M = (m1 + m2 + m3) % 60;
							if(H >= 24 || M == 0) continue;
							if((ll)h1 * m2 * m3 * M + (ll)h2 * m1 * m3 * M + (ll)h3 * m1 * m2 * M == (ll)H * m1 * m2 * m3)
							{
								if(need-- == 0)
                                {
								    cout << setfill('0') << setw(2) << h1 << ":" << setw(2) << m1 << " " << setw(2) << h2 << ":" << setw(2) << m2 << " " << setw(2) << h3 << ":" << setw(2) << m3;
                                    return 0;
                                }
							}
						}
					}
				}
			}
		} 
	}
	cout << -1;
    return 0;
}
```
:::
