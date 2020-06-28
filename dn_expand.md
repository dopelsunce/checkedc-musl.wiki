```
#include <stdchecked.h>
// Bounds: base : bounds(base, end), src : bounds(src, end), dest : count(space > 254 ? 254 : space)
checked int __dn_expand(const unsigned char *base : bounds(base, end) itype(nt_array_ptr<const unsigned char>), 
	const unsigned char *end : itype(ptr<const unsigned char>), 
	const unsigned char *src : bounds(src, end) itype(nt_array_ptr<const unsigned char>), 
	char *dest : count(space > 254 ? 254 : space) itype(nt_array_ptr<char>),
	int space)
{
	nt_array_ptr<const unsigned char> p : bounds(base, end) = src;
	// const unsigned char *p = src;
	ptr<const char> dbegin = dest;
	int len = -1, i, j;
	if (p==end || space <= 0) return -1;
	ptr<const char> dend = dest + (space > 254 ? 254 : space);
	/* detect reference loop using an iteration counter */
	for (i=0; i < end-base; i+=2) {
		/* loop invariants: p<end, dest<dend */
		if (*p & 0xc0) {
			if (p+1==end) return -1;
			j = ((p[0] & 0x3f) << 8) | p[1];
			if (len < 0) len = p+2-src;
			if (j >= end-base) return -1;
			p = base+j;
		} else if (*p) {
			if (dest != dbegin) *dest++ = '.';
			j = *p++;
			if (j >= end-p || j >= dend-dest) return -1;
			while (j--) *dest++ = *p++;
		} else {
			*dest = 0;
			if (len < 0) len = p+1-src;
			return len;
		}
	}
	return -1;
}

int main(void)
{
	unsigned char packet[] = {2,'p','q',0xc0,5,0};
	char name[] = "XXXX";
	int r;

	/* non-empty name with pointer to 0 */
	r = __dn_expand(packet, packet+6, packet, name, 3);
	return r;
}

```