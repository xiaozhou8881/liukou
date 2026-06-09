const VALID_CODES = {
    'ABC111': '客户A',
    'ABC222': '客户B',
    'ABC333': '客户C',
    'ABC555': '客户B',
    'ABC666': '客户C', 
    'ABC777': '客户B',
    'ABC888': '客户C', 
    'ABC999': '客户B',
    'ABC000': '客户C',
};

function getFingerprint(headers) {
    const ua = headers['user-agent'] || '';
    const acceptLang = headers['accept-language'] || '';
    return Buffer.from(ua.slice(0, 50) + acceptLang.slice(0, 30)).toString('base64').slice(0, 32);
}

exports.handler = async (event) => {
    const headers = {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Headers': 'Content-Type',
        'Access-Control-Allow-Methods': 'POST, OPTIONS',
    };
    if (event.httpMethod === 'OPTIONS') {
        return { statusCode: 200, headers, body: '' };
    }
    if (event.httpMethod !== 'POST') {
        return { statusCode: 405, headers, body: JSON.stringify({ ok: false, msg: 'Method Not Allowed' }) };
    }
    try {
        const body = JSON.parse(event.body);
        const { code } = body;
        if (!code || !VALID_CODES[code]) {
            return { statusCode: 200, headers, body: JSON.stringify({ ok: false, msg: '验证码无效' }) };
        }
        const fp = getFingerprint(event.headers);
        const key = `code_${code}`;
        const stored = await Blobs.get(key);
        if (stored) {
            const data = JSON.parse(stored);
            if (data.fp !== fp) {
                return { statusCode: 200, headers, body: JSON.stringify({ ok: false, msg: '该验证码已在其他设备上使用' }) };
            }
            return { statusCode: 200, headers, body: JSON.stringify({ ok: true, token: key, name: VALID_CODES[code] }) };
        }
        await Blobs.set(key, JSON.stringify({ fp, time: Date.now(), name: VALID_CODES[code] }));
        return { statusCode: 200, headers, body: JSON.stringify({ ok: true, token: key, name: VALID_CODES[code] }) };
    } catch (e) {
        return { statusCode: 200, headers, body: JSON.stringify({ ok: false, msg: '服务器错误' }) };
    }
};