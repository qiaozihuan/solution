$~~~~~~~$ 读完题目后，注意到，不知道怎么 dp（注意力惊人），于是暴力枚举每种情况，从小到大枚举每个位置可以填哪个字母，发现枚举位置时只能从左上角从小到大枚举字母，或者从右下角从大到小枚举字母，所以我们从左上角开始枚举，在前往下一个格子的时候，只能到与此时处理完的格子相连的格子，因为如果对于当前要填的字母 ${x,y(x+1=y)}$，若填完 $x$ 后不将 $y$ 填到相邻的格子里，如图 1，因为是按照顺序填入字母的，所以结果肯定无解。![](https://cdn.luogu.com.cn/upload/image_hosting/xvbd2u83.png) 
又能发现，因为是从左上角从小到大开始枚举的，所以已经处理过的格子里，每一行处理的格子数不比下一行小，就是呈不下降的样子，如图 2。如果不是，那么在拐回去处理剩下的格子时，由于处理格子是从小到大枚举的，所以说也一定是无解的，如图 3。![](https://cdn.luogu.com.cn/upload/image_hosting/7l0unwkx.png)
所以枚举的时候，发现是没有后效的，可以记忆化搜索，用 ${f_{a,b,c,d,e}}$ 表示第一行填 $a$ 个、第二行填 $b$ 个、第三行填 $c$ 个、第四行填 $d$ 个、第五行填 $e$ 个的时候的方案数。当知道怎么求所有方案数后该怎么处理两种询问呢，我们发现，在搜索可行方案的时候，我们可以固定某一格子必须是什么，然后得到此情况下的方案数，然后可以从第一个格子开始，枚举“${Axx\cdots xx}$”开头的字符串有多少个，这样说可能不太好理解，就是要求字典序排序后第 ${x}$ 个序列，就可以求出来“${ABC\cdots Y}$”的方案数，加上“${AC\cdots Y}$”，的方案数，如果总数超过 ${x}$，就往后限制一位，一直逼近到 ${x}$，就可以得到字符串 ${S}$（因为是一位一位枚举逼近的，所以说逼近到 ${x}$ 时，已经枚举出 ${S}$ 了）。同理，求某字符串是第几个时，也枚举字符，累加每种方案数，直到等于原字符串即可。
终于，完成了此题，撒花。
```cpp
#include<bits/stdc++.h>
using namespace std;
char s[100000],res[100000];
int f[6][6][6][6][6],hs;
int dfs(int a,int b,int c,int d,int e,int n){
	if(n==25) return 1;
	int ans=f[a][b][c][d][e];
	if(ans) return ans;
	if(b<a&&(!res[b+5]||res[b+5]==n+'A')){
		ans+=dfs(a,b+1,c,d,e,n+1);
	}
	if(a<5&&(!res[a]||res[a]==n+'A')){
		ans+=dfs(a+1,b,c,d,e,n+1);
	}
	if(c<b&&(!res[c+10]||res[c+10]==n+'A')){
		ans+=dfs(a,b,c+1,d,e,n+1);
	}
	if(d<c&&(!res[d+15]||res[d+15]==n+'A')){
		ans+=dfs(a,b,c,d+1,e,n+1);
	}
	if(e<d&&(!res[e+20]||res[e+20]==n+'A')){
		ans+=dfs(a,b,c,d,e+1,n+1);
	}
	f[a][b][c][d][e]=ans;
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	char c;
	cin>>c;
	if(c=='N'){
		cin>>hs;
		for(int i=0;i<=24;i++){
			for(res[i]='A';res[i]<='Y';res[i]++){
				memset(f,0,sizeof(f));
				int ans=dfs(0,0,0,0,0,0);
				if(ans>=hs){
					break;
				}
				hs-=ans;
			}
		}
		for(int i=0;i<=24;i++){
			cout<<res[i];
		}
		cout<<"\n";
	}else{
		for(int i=0;i<=24;i++){
			cin>>s[i];
		}
		int ans=1;
		for(int i=0;i<=24;i++){
			for(res[i]='A';res[i]<s[i];res[i]++){
				memset(f,0,sizeof(f));
				ans+=dfs(0,0,0,0,0,0);
			}
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
