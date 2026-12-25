考虑构建笛卡尔树。在一般的笛卡尔树构建过程中，需要通过 $a_j$ 与 $a_i$ 的大小比较来实现。在此题中，可以发现由于笛卡尔树上任意节点覆盖的区间都被其祖先覆盖的区间包含，则我们可以通过判断区间是否包含来构建笛卡尔树。

如何做到这一点？设目前单调栈最上面的值是 $j$，如 $j$ 能成为 $i$ 的父亲，那么 $i$ 能覆盖的区间左端为 $j+1$，这说明 $i$ 能覆盖的区间右端为 $i + \frac{b_i}{i - j} - 1$。设 $j$ 能覆盖的区间右端为 $r_j$，则一定满足 $b_i \equiv 0 \pmod {i - j}$ 且 $i + \frac{b_i}{i - j} - 1 \le r_j$。如不满足任意一个条件，将 $j$ 弹出即可。如找到父亲 $fa$，容易算出能覆盖的区间左端 $l_i = fa + 1$，右端 $r_i = i + \frac{b_i}{i - fa} - 1$。其他部分与正常笛卡尔树相同。

考虑得出笛卡尔树之后应如何构造。直接 dfs 一遍笛卡尔树如 $i$ 覆盖的区间与 $fa_i$ 相同，那么 $a_i = a_{fa_i}$，否则 $a_i = a_{fa_i} + 1$。

总复杂度 $\mathcal{O}(n)$。

```cpp
int n,sk[5000005],tp,l[5000005],r[5000005],ls[5000005],rs[5000005],fa[5000005],ans[5000005];
ll b[5000005];
void solve(){
	gi(n);
	fo(i,1,n)gi(b[i]);
	fo(i,1,n){
		int tmp=tp;
		while(tmp&&(b[i]%(i-sk[tmp])||i+b[i]/(i-sk[tmp])-1>r[sk[tmp]]))tmp--;
		if(tmp)rs[sk[tmp]]=i,fa[i]=sk[tmp];
		if(tmp<tp)ls[i]=sk[tmp+1],fa[sk[tmp+1]]=i;
		l[i]=fa[i]+1,r[i]=i+b[i]/(i-fa[i])-1,tp=tmp,sk[++tp]=i;
	}
	fd(i,n,1)if(l[i]==1&&r[i]==n){//具体实现中 dfs 可能会 TLE
		sk[tp=1]=i,ans[i]=1;
		int p=1;
		while(p<=tp){
			int x=sk[p++];
			ans[x]=ans[fa[x]]+(l[x]^l[fa[x]]||r[x]^r[fa[x]]);
			if(ls[x])sk[++tp]=ls[x];
			if(rs[x])sk[++tp]=rs[x];
		}
		break;
	}
	fo(i,1,n)print(ans[i]),pc(' ');
}
```
