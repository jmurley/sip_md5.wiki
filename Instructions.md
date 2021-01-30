Commands:</br>
Arguments needed: nonce nonceCount realm cnonce qop algorithm password username entitybody (optional Digest URI)</br>
digest URI only needs to be used if it is different than the digest realm.</br>
</br>
Example: filename    nonce    ncount         digest realm   cnonce   qop  algorithm  password  username  entity body  digest URI (optional)</br>
command: sip_md5.py 34000dfg 00000001 sip:sip.example.com  ytedf745h auth    MD5     password 7001234567 EntityBody    sip:proxy.sip.com</br>
</br>
Valid choices for qop should be either auth, auth-init, or none</br>
Valid choices for MD5 should be MD5 or MD5-sess</br>
If there is no entity body just put none.  If entity body includes spaces surround the entity body with double quotes.</br>
</br>
windows usage, no digest uri given:</br>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none</br>
</br>
Windows usage, digest uri given:</br>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com</br>
</br>
Linux usage, no digest uri given:</br>
./sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none</br>
</br>
Linux usage, digest uri given:</br>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com</br>

