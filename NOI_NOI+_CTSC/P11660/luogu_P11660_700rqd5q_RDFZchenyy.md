场上首杀。

总体上感觉是非常顺理成章的一道题。

---

给定长为 $n$ 的整数序列，$m$ 次询问，每次给出 $l,r,a,b$，求 $f(x)=\lfloor\frac{a+x}{b}\rfloor$ 代入 $a_l\sim a_r$ 后相邻相同的对数。

对于 $100%$ 的数据 $n,m\le 10^5,b\le 500$。

---

我们几乎已经会做这道题。

**【解法 1】**

如果我们可以处理出 $(i,i+1)$ 在模每个 $b$ 余 $i$ 时可不可行，并做前缀和，每次拿两个东西相减，就可以轻松地完成本题，时空复杂度均为 $O(nb^2)$。

---

为了加速这个过程，我们需要发现一些结论。

**【结论 1】**

对于同一个 $b$，$f(a_i)=f(a_{i+1})$ 时 $b$ 的取值构成 $O(1)$ 个连续段。

---

由这个结论，显然可以更加快速地预处理出来每一位置的前缀和数组对不同的余数 $i$ 的差分。

请注意，我们只能预处理出来，而如果希望保存下来，复杂度仍然是 $O(nb^2)$，而预处理复杂度仅为 $O(nb)$。

如果无法保存全部内容，我们考察只保存一部分值。

**【正确解法】**

我们考虑维护这个差分数组，每 $s$ 个保存一次。

则我们保存的时空复杂度均为 $O(\frac ns b^2)$

于是我们在处理某一个询问时，先找到它之前最靠近它的一个差分数组，拷贝后模拟 $O(s)$ 次，接着以 $O(b)$ 的时间复杂度将在余数上差分的前缀和数组还原为合法与否的前缀和数组。

请注意：我们的复杂度即为 $O(\frac ns b^2+nb+ms+mb)$，使 $s=b$，即 $O(nb+mb)$。

```cpp
#include<bits/stdc++.h>

#define MAXN 100005

int n,m;
int p[MAXN];
const int V=1000;
int s[505][205][505];
int tp[100005],tb[100005];
int l,r,a,b;
int ans;

void chk(int* li,int i,int b){
    if(abs(p[i]-p[i+1])>=b) li[0]++,li[b]--;
    else if((p[i]/b)==(p[i+1]/b)){
        int x=p[i]%b,y=p[i+1]%b;
        if(x>y) std::swap(x,y);
        li[b-y]++;
        li[b-x]--;
    }else{
        int x=b-(std::min(p[i],p[i+1])%b);
        int y=b-(std::max(p[i],p[i+1])%b);
        li[0]++;
        li[x]--;
        li[y]++;
    }

    return;
}

int main(){
	std::ios::sync_with_stdio(false);
	
	std::cin>>n>>m;
	for(int i=1;i<=n;i++) std::cin>>p[i];
	for(int b=1;b<=500;b++){
		for(int i=1;i<=n-1;i++){
			// int x=p[i]%b,y=p[i+1]%b;
			// if(x>y) std::swap(x,y);
            chk(s[b][i/V+1],i,b);
			// s[b][i/V+1][b-y]++;
			// s[b][i/V+1][b-x]--;
		}
		for(int i=1;i<n/V+1;i++){
			for(int j=0;j<b;j++){
				s[b][i][j]+=s[b][i-1][j];
			}
		}
	}
	for(int i=1;i<=m;i++){
		std::cin>>l>>r>>a>>b;
		l^=ans,r^=ans,a^=ans,b^=ans;
        a%=b;
		int x=l/V,y=r/V; 
		--l,--r;
		for(int j=0;j<b;j++){
			tp[j]=s[b][x][j];
			tb[j]=s[b][y][j];
		}
		for(int j=std::max(x*V,1);j<=l;j++){
			int x=p[j]%b,y=p[j+1]%b;
			if(x>y) std::swap(x,y);
            chk(tp,j,b);
		}
		for(int j=std::max(y*V,1);j<=r;j++){
			int x=p[j]%b,y=p[j+1]%b;
			if(x>y) std::swap(x,y);
            chk(tb,j,b);
		}
		for(int j=1;j<b;j++) tp[j]+=tp[j-1],tb[j]+=tb[j-1];
		std::cout<<(ans=(r-l-tb[a]+tp[a]))<<'\n';
	}
	
	return 0;
}
```
