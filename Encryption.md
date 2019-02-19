package com.vz.CustomerActivation.NTLS.API;

import java.io.UnsupportedEncodingException;

import org.apache.commons.codec.binary.Base64;
import org.apache.commons.codec.binary.StringUtils;

public class Encryption {
    public static void main(String[] args) throws UnsupportedEncodingException {

        String e = encrypt("password");
        System.out.println("Encoded = " +  e);
        System.out.println("decoded = " +  decrypt(e));

    }

    public static String decrypt(String s) {
        return StringUtils.newStringUtf8(Base64.decodeBase64(s));
    }
    public static String encrypt(String s) {
        return Base64.encodeBase64String(StringUtils.getBytesUtf8(s));
    }
}