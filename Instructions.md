Commands:</p>
Arguments needed: nonce nonceCount realm cnonce qop algorithm password username entitybody (optional Digest URI)</p>
digest URI only needs to be used if it is different than the digest realm.</p>
</p>
Example: filename    nonce    ncount         digest realm   cnonce   qop  algorithm  password  username  entity body  digest URI (optional)</p>
command: sip_md5.py 34000dfg 00000001 sip:sip.example.com  ytedf745h auth    MD5     password 7001234567 EntityBody    sip:proxy.sip.com</p>
</p>
Valid choices for qop should be either auth, auth-init, or none</p>
Valid choices for MD5 should be MD5 or MD5-sess</p>
If there is no entity body just put none.  If entity body includes spaces surround the entity body with double quotes.</p>
</p>
windows usage, no digest uri given:</p>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none</p>
</p>
Windows usage, digest uri given:</p>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com</p>
</p>
Linux usage, no digest uri given:</p>
./sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none</p>
</p>
Linux usage, digest uri given:</p>
python sip_md5.py 0eeac66d97ab 00000001 hpbx15060udp.appiaservices.com oQ76wBG/U5fHEbk auth MD5 123456 9497670123 none example.com</p>

