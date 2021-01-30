Commands:
Arguments needed: nonce nonceCount realm cnonce qop algorithm password username entitybody (optional Digest URI)
digest URI only needs to be used if it is different than the digest realm.

Example: filename    nonce    ncount         digest realm   cnonce   qop  algorithm  password  username  entity body  digest URI (optional)
         ----------------------------------------------------------------------------------------------------------------------------------
command: sip_md5.py 34000dfg 00000001 sip:sip.example.com  ytedf745h auth    MD5     password 7001234567 EntityBody    sip:proxy.sip.com

Valid choices for qop should be either auth, auth-init, or none
Valid choices for MD5 should be MD5 or MD5-sess
If there is no entity body just put none.  If entity body includes spaces surround the entity body with double quotes.

windows usage, no digest uri given:
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none

Windows usage, digest uri given:
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com

Linux usage, no digest uri given:
./sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none

Linux usage, digest uri given:
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com

